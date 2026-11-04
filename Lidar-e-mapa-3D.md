# Lidar MID-360 e mapa 3D (nov/2026)

## No robô (init)
- `robo_g1/lidar_servidor.py` (sobe pelo `init_prometheus-vla.sh` com `USE_LIDAR=true`): liga o Livox MID-360 pelo Livox-SDK2 e publica
  - **pontos** crus em `tcp://192.168.123.164:5558` (float32 x, y, z em m + refletividade, lotes de ~0,1 s, ~110 mil pontos/s);
  - **IMU do lidar** em `tcp://192.168.123.164:5559` (200 Hz, média a cada 20 ms; acelerômetro em g, giroscópio em rad/s).
- Log: `~/lidar_servidor.log` no robô (as mensagens do SDK vão para /dev/null).
- O MID-360 está **de cabeça para baixo** no G1 (virada `rx` = diag(1, −1, −1)). Vê de −52° a +7° em elevação: **não enxerga a mesa a menos de ~0,45 m** à frente.

## Na PGX
- `wla/mapa_nvblox.py` (screen `mapa`, `bash lerobot-ext/wla/sobe_mapa_nvblox.sh`): mapa **TSDF na GPU com o nvblox**, só com o lidar (padrão). HTTP `:8603` — `/mapa.json` (malha, cubos 1 cm grosso→fino, mesa, tampo deduzido, folga dos braços), `/vivo.json` (juntas + modelo de colisão, ~4 Hz), `/limpa`.
- `wla/mapa_ocupacao.py`: o mapa antigo (log-odds em CPU) e as peças que o nvblox reaproveita (pose, IMU, filtro do corpo, mesa).
- Pose: juntas (lowstate :6001) → FK → torso → lidar, com a correção da calibração e o **ajuste vivo pelo IMU do lidar x IMU da pelve** (limitado a 3°).
- **Modelo de colisão do corpo** (`corpo_colisao`): 41 cápsulas/esferas do URDF (ombros, mãos com dedos, pernas, pés, tronco, cabeça) + 2 cm; o que cai dentro não entra no mapa. Aparece em laranja no 3D das cabines.
- Pontos falsos do lidar ("rampa" na frente do robô): faixa de baixo do campo (< −43°) a menos de 0,8 m — cortados.

## Calibração
- `wla/calibra_lidar_camera.py` → `~/mapas/calib_lidar_camera.json`: nivela o lidar pela gravidade (IMU da pelve; estava 0,78° torto) e encaixa a ZED no lidar (busca global + ICP com prior). Pelve a 0,773 m do chão.
- `wla/grava_servo_camera.py` → `~/servo_camera.json` com a pose calibrada da ZED **e a distorção de fábrica** (sem ela o pinhole errava até 85 px nas bordas).
- A profundidade **estéreo da ZED** erra ~11 cm a 1 m e inventa pontos na mesa branca → fora do mapa (só o lidar). A ZED continua sendo a câmera do modelo WLA.

## nvblox na GB10 (sm_121)
Tudo em `~/nvblox_teste` na PGX (sem sudo): núcleo com `-DCMAKE_CUDA_ARCHITECTURES=121` (721/721 testes ok) e `nvblox_torch` num ambiente separado (`~/nvblox_teste/env`, Python 3.12 + torch 2.9.1 cu130). Correções necessárias:
1. `torch/include/ATen/core/List_inl.h:201` — o nvcc 13 não aceita o `decltype(...)::difference_type`: trocado por `std::ptrdiff_t` (só no ambiente separado).
2. `-lcudnn`: link simbólico para o `libcudnn.so.9` do pip.
3. **Bug do nvblox_torch**: `Sensor.from_lidar` repassa `(vertical_fov, min_range)` trocados para o C++ — chame `from_lidar(n_az, n_el, min_range, vertical_fov)`.
4. Imagens com altura **múltipla de 8** (sphere tracer).
5. `query_layer(QueryType.ESDF, ...)` precisa de N×4 (x, y, z, raio).
Desempenho: imagem do lidar ~15 ms, malha + análise ~130–250 ms (1 Hz).

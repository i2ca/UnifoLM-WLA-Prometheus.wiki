# Simulação do café + modelos (para quem vai rodar fora da PGX)

Esta página é o caminho curto para rodar a **cena do café no MuJoCo com o WLA v15 controlando o G1**, num PC com GPU
ou na Athena, sem o robô. O simulador publica as mesmas portas do robô real, então o executor e a cabine são os mesmos
que usamos no G1.

> ⚠️ **17/12:** a cena compilada (`unitree-g1-mujoco/cena_v2/`) entra no repositório na segunda (22/12); até lá o
> `sim_instala.sh` avisa que ela falta. Os pesos e os scripts já estão prontos.

## O que vai rodar

| Peça | Onde está | Porta |
|---|---|---|
| Simulador, cena v2 (G1 + Dex3 da NVIDIA, mesa branca, caneca, coador) | `lerobot-ext/wla/sim_cafe_v2.py` + `unitree-g1-mujoco/cena_v2/` | 8610 (vista web), 5555 e 6000–6007 (robô falso) |
| Servidor do WLA v15 | `lerobot-ext/wla/servidor_wla_dex3.py` | 8601 |
| Executor + cabine | `lerobot-ext/wla/roda_wla_real.py` (via `sobe_cabine_wla.sh`) | 8090 |
| ER-1 (opcional) | `lerobot-ext/wla/er1_pergunta.py`, `cabine_er1.py` | 8098 / 8092 |

## Modelos (Hugging Face)

| Modelo | Repositório | Tamanho |
|---|---|---|
| WLA base da Unitree | [unitreerobotics/UnifoLM-WLA-1.0-Base](https://huggingface.co/unitreerobotics/UnifoLM-WLA-1.0-Base) | público |
| **WLA v15@2500 (Prometheus, café)** | [LCAD-UFES/prometheus-wla-v15](https://huggingface.co/LCAD-UFES/prometheus-wla-v15) | 12,7 GB, **privado** |
| ER-1 base da Unitree | [unitreerobotics/UnifoLM-ER-1](https://huggingface.co/unitreerobotics/UnifoLM-ER-1) | público |
| **ER-1 adaptador LoRA v3** | [LCAD-UFES/prometheus-er1-lora-v3](https://huggingface.co/LCAD-UFES/prometheus-er1-lora-v3) | 253 MB, **privado** |

Os do Prometheus são **privados**, na organização [LCAD-UFES](https://huggingface.co/LCAD-UFES): crie uma conta no Hugging Face, peça ao Miguel para entrar na organização e rode `hf auth login` com um token de leitura seu. Os datasets também estão lá, **públicos** (`prometheus-g1-dex3-*`, bruto e `-wla`): lista em `DATASETS.md` do repositório.

## Requisitos

- GPU NVIDIA com **≥ 24 GB** (o servidor usa ~13 GB; ligar o ER-1 pede mais). Na Athena (A100 80 GB) cabe tudo.
- Linux, Python 3.10+, CUDA 12.x, ~40 GB de disco para os pesos.
- Não precisa de `flash-attn`: sem ele o WLA usa SDPA (o v15 foi treinado assim na Athena).

## Instalação (PC ou Athena, igual)

```bash
git clone --recursive https://github.com/i2ca/UnifoLM-WLA-Prometheus ~/DEV/UnifoLM-WLA-Prometheus
git clone https://github.com/unitreerobotics/unifolm-wla ~/DEV/unifolm-wla && cd ~/DEV/unifolm-wla && git checkout 0a1aa87
```

1. **Ambiente do modelo** (`unifolm-wla`): siga o README da Unitree (conda/uv com as dependências do `uv.lock`) e
   acrescente `pip install peft pyzmq scipy websockets msgpack`.
2. **Ambiente do simulador** (venv separado, só MuJoCo 3.2.6):
   ```bash
   bash ~/DEV/UnifoLM-WLA-Prometheus/lerobot-ext/wla/sim_instala.sh        # cria ~/sim_cafe_env e tira uma foto de teste
   ```
3. **Pesos:**
   ```bash
   conda activate unifolm-wla && hf auth login
   bash ~/DEV/UnifoLM-WLA-Prometheus/lerobot-ext/wla/sim_baixa_modelos.sh          # ER1=1 baixa também o ER-1
   ```

## Rodar

```bash
conda activate unifolm-wla
CUDA_VISIBLE_DEVICES=0 bash ~/DEV/UnifoLM-WLA-Prometheus/lerobot-ext/wla/sim_roda_cafe.sh
```

O script sobe o simulador, depois o servidor (~2 min para carregar), e roda o executor contra o simulador. Abra:
- **http://localhost:8610**: o robô simulado (vista que gira com o mouse + câmeras);
- **http://localhost:8090**: a cabine. Aperte **"pegar caneca"** e depois **"caneca → coador"**, ou escreva a frase.

**Na Athena**, faça o túnel do seu PC e abra os mesmos endereços:

```bash
ssh -N -L 8610:localhost:8610 -L 8090:localhost:8090 <usuario>@<athena>
```

Opções: `ALEATORIO=1` sorteia as posições da caneca e do coador; `RUN=... PASSO=...` troca o modelo. Logs:
`~/sim_cafe.log` e `~/wla_servidor_dex3.log`. Para parar: Ctrl+C no executor, `kill $(cat /tmp/sim_cafe_$USER.pid)`
e `pkill -u $USER -f "servidor_wla_[d]ex3"`.

**Só uma simulação por máquina:** as portas 5555/6000–6007/8090/8610 são fixas. Na Athena, combine com quem mais
estiver usando.

## Frases das tarefas (iguais às do dataset)

- `Pick up the white mug.`
- `Place the white mug under the coffee dripper.` (com "dripper", não "strainer": ver [Lições aprendidas](Licoes-Aprendidas), item 19)

## O que esperar

O v15 foi treinado **só com imagens reais**. A imagem simulada é diferente (mesa, luz, texturas), então no simulador
o modelo erra mais que no robô. O simulador serve para:
- testar o encanamento: protocolo, IK, dedos, segurança e cabine;
- desenvolver sem o robô;
- gerar demonstrações por script (`demo_caneca_v2.py`, IK + mão em pé; 9/10 pegam a caneca) para um futuro co-treino
  sim + real.

Falta ainda: a mesa igual à real (pano branco, medidas) e gravar as demonstrações no formato LeRobot do treino.

## Scripts da cena v2

| Script | Faz |
|---|---|
| `sim_cafe_v2.py --web 8610 [--aleatorio 1]` | o simulador (robô falso) |
| `sim_cafe_v2.py --foto /tmp/v2.jpg` | só as câmeras e sai |
| `demo_caneca_v2.py` | demonstração por script: pega a caneca |
| `testa_pega_v2.py` / `testa_cena_v2.py` | varreduras da pega e da cena |

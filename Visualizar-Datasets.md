# Ver os episódios

## `viz_episodios.py` (Rerun)

Ele mantém a janela aberta e troca de episódio por comando: Enter ou `n` para o próximo, `p` para o
anterior, um número para ir direto a um episódio e `l` para listar. Mostra as câmeras, a ação, o estado e
a pressão das mãos.

```bash
cd lerobot-ext && python viz_episodios.py --root meu_dataset/maca_x_preto_2026-09-30
```

## `tracelr` (Rust, rápido, com a trajetória das duas mãos)

É um visualizador de datasets LeRobot (v2.1 e v3.0):
- vídeo em tempo real;
- grade com vários episódios ao mesmo tempo (tecla `G`);
- anotação de frases (`--annotate`);
- **trajetória 3D da mão**, calculada por cinemática a partir do URDF.

**Adaptado para o G1:**
- **Duas mãos:** a trajetória da mão **direita** sai na cor do tema e a da **esquerda** em **azul**. O fim
  de cada cadeia é a palma (`*_hand_palm_link`).
- **Juntas casadas pelo nome:** as colunas do SDK da Unitree (`kLeftShoulderPitch.q`) são ligadas às juntas
  do URDF (`left_shoulder_pitch_joint`). Com as pernas e a cintura gravadas, o tronco entra na conta.
- **Unidades:** `.q` é lido em radianos e `.pos` em graus, como no SO101.
- **Conferido contra o MuJoCo** na pose de partida: as duas palmas batem com 1,6 mm de diferença
  (`cargo test`, `TRACELR_FK_REF`).

```bash
cd lerobot-ext/tracelr && bash ver_dataset.sh ../meu_dataset/copo_branco_2026-10-01
```

| Tecla | Faz |
|---|---|
| ← / → | troca de episódio |
| Espaço | toca / pausa |
| **C** | troca de câmera (abre na da **cabeça**; depois os punhos) |
| **T** | trajetória 3D das duas mãos, com legenda |
| **G** | grade com vários episódios |

Para abrir direto em outra câmera, use `--camera wrist_right`.

O `ver_dataset.sh` já passa o URDF do G1 e contorna o erro de compilação do FFmpeg
(`'limits.h' file not found`) com `BINDGEN_EXTRA_CLANG_ARGS`.

## Exemplos

Os datasets são grandes demais para o git. Ficam na organização [LCAD-UFES](https://huggingface.co/LCAD-UFES) do
Hugging Face (**privados**: entre na organização e rode `hf auth login`) e no `/data` da Athena. Cada tarefa tem o
**bruto** (`prometheus-g1-dex3-<tarefa>`, como a teleoperação gravou) e o **convertido** (`...-wla`, o do treino); a
lista completa está em [`DATASETS.md`](../../DATASETS.md). Exemplos:

| Dataset (bruto) | Episódios | Frase |
|---|---|---|
| [prometheus-g1-dex3-apple-on-black-x](https://huggingface.co/datasets/LCAD-UFES/prometheus-g1-dex3-apple-on-black-x) | 50 (27 569 quadros) | Pick up the apple and place it on the black X. |
| [prometheus-g1-dex3-cafe2-pick-white-mug](https://huggingface.co/datasets/LCAD-UFES/prometheus-g1-dex3-cafe2-pick-white-mug) | 50 (18 453 quadros) | Pick up the white mug. |
| [prometheus-g1-dex3-cafe3-mug-under-dripper](https://huggingface.co/datasets/LCAD-UFES/prometheus-g1-dex3-cafe3-mug-under-dripper) | 25 (6 752 quadros) | Place the white mug under the coffee dripper. |

Os antigos públicos em `Mrwlker/*` (setembro/outubro) continuam lá, mas a referência agora é a LCAD-UFES.

Para baixar:

```bash
hf download LCAD-UFES/prometheus-g1-dex3-apple-on-black-x --repo-type dataset --local-dir lerobot-ext/meu_dataset/maca_x_preto_2026-09-30
cd lerobot-ext/tracelr && bash ver_dataset.sh ../meu_dataset/copo_branco_2026-10-01
```

| Tecla | Faz |
|---|---|
| ← / → | troca de episódio |
| Espaço | toca / pausa |
| **C** | troca de câmera (abre na da **cabeça**; depois os punhos) |
| **T** | trajetória 3D das duas mãos, com legenda |
| **G** | grade com vários episódios |

Para abrir direto em outra câmera, use `--camera wrist_right`.

O `ver_dataset.sh` já passa o URDF do G1 e contorna o erro de compilação do FFmpeg
(`'limits.h' file not found`) com `BINDGEN_EXTRA_CLANG_ARGS`.

## Exemplos

Os datasets são grandes demais para o git e ficam no Hugging Face Hub (público) e no `/data` da Athena:

| Dataset | Episódios | Frase |
|---|---|---|
| [Mrwlker/maca_x_preto_2026-09-30](https://huggingface.co/datasets/Mrwlker/maca_x_preto_2026-09-30) | 50 (27 569 quadros, 422 MB) | Pick up the apple and place it on the black X. |
| [Mrwlker/copo_branco_2026-10-01](https://huggingface.co/datasets/Mrwlker/copo_branco_2026-10-01) | 47 (9 533 quadros, 97 MB) | Pick up the white mug. |
| [Mrwlker/copo_no_coador_2026-10-01](https://huggingface.co/datasets/Mrwlker/copo_no_coador_2026-10-01) | 50 (15 531 quadros, 160 MB) | Place the white mug under the coffee strainer. |

Para baixar:

```bash
huggingface-cli download Mrwlker/maca_x_preto_2026-09-30 --repo-type dataset --local-dir lerobot-ext/meu_dataset/maca_x_preto_2026-09-30
cd lerobot-ext/tracelr && bash ver_dataset.sh ../meu_dataset/maca_x_preto_2026-09-30
```

As rodadas do robô real (`~/wla_real_runs/<data>`) guardam, a cada consulta ao modelo:
- as imagens;
- o trecho previsto;
- as juntas;
- a trajetória.

Elas podem ser vistas com `relatorio_wla_real.py` e `replay_wla.py` (ver [Servidor e execução](Servidor-e-Execucao)).

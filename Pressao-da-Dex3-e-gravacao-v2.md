# Pressão da Dex3 e gravação v2 (nov/2026)

- Cada Dex3 tem **9 almofadas × 12 canais = 108** valores de pressão (sensores tipo barômetro: ~101 kPa em repouso; 30000 = canal sem sensor). O toque aparece como **aumento** sobre o repouso de cada canal; o ruído é ~0,1 kPa.
- **Até 03/11 a gravação cortava em 33 valores** (só as 2–3 primeiras almofadas). Corrigido em `robot/unitree_g1/unitree_g1_dex3.py` e `init_lerobot_record_v2.py` (`PRESSAO_N = 108`).
- Conversor `wla/treino/converte_dataset_dex3_wla.py`: gera `observation.state.left_pressure` / `right_pressure` = **9 valores por mão** (kPa acima do repouso, repouso = 5º percentil de cada canal no episódio). Gravações antigas saem com zeros.
- Painel do init (`:8095`), cartão "Teste de pressão da Dex3": fechar/abrir a mão, zerar, gravar 20 s em `~/testes_pressao/` no robô. Use com o executor do WLA parado.

## Yamls de gravação (config/record/)
| yaml | dataset | frase |
|---|---|---|
| `record_vr_teste_pressao.yaml` | `meu_dataset/teste_pressao_dex3` | teste de 1–2 episódios |
| `record_vr_cafe_caneca_no_coador_v2.yaml` | `meu_dataset/cafe_caneca_no_coador_v2` | "Place the white mug under the coffee strainer." |
| `record_vr_cafe_pegar_caneca_v2.yaml` | `meu_dataset/cafe_pegar_caneca_v2` | "Pick up the white mug." |

O roteiro de cada um (variação do coador, da caneca e da altura da mesa; mão visível na câmera da cabeça; apoiar ~1 s antes de soltar) está no comentário do topo do yaml.

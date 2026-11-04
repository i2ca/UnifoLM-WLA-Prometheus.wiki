# Por que o v8 erra ao colocar a caneca no coador (análise de 03/11)

Comparando as rodadas no robô com os 30 episódios de treino `G1_Dex3_Cafe_Caneca_No_Coador`:

| | treino | robô (3 rodadas) |
|---|---|---|
| mão ao **pegar**, z (pelve) | 2,1 ± 1,4 cm | 4,5–5,5 cm |
| mão ao **soltar** (x, y, z) | 48,1 · −8,8 · **7,1 ± 0,9** | ~49 · −12 a −14 · **~14,3** |
| cintura (yaw) ao soltar | 0,45 | 0,45–0,48 |
| mão na imagem da cabeça ao soltar (u, px de 640) | 548 ± 19 (nunca fora) | 600–682 (na borda / fora) |

- O braço obedece: quem decide parar ~7 cm alto é o **modelo** — ele repete o movimento decorado de uma cena fixa.
- A altura da pelve muda entre inits (a mesa saiu 2,4–3,4 cm mais alta em relação à pelve que no treino).
- O coador estava em outro lugar (x 61, y −3 cm) e a mão sai da imagem da cabeça no fim do movimento.
- O roll da cintura cede até 5° com a caneca (rigidez 100/4, mais alta esquenta) — a câmera inclina junto.
- Os dados não tinham pressão: o modelo não tem como aprender "soltar quando apoiou".

Plano: gravar ~45 episódios v2 com variação de propósito + pressão (e um dataset curto de pegar/apoiar/soltar objetos variados) e afinar a partir do v8 12000 (LoRA no VLM, DiT inteiro, projetor de estado com a pressão começando em zero).

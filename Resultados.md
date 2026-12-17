# Resultados

## Dataset da maçã (30/09)

50 episódios de "Pick up the apple and place it on the black X.", com 27 569 quadros a 30 fps (18,4 s em média).

## Avaliação nos dados de treino (~400 trechos fixos, passo 8 000)

| Métrica | Ação = comando (30/09) | **Ação = mão medida (01/10)** |
|---|---|---|
| erro total da ação (MSE normalizado) | 0,115 | **0,027** |
| pose da mão direita | 0,52 | **0,073** |
| pose da mão esquerda | 0,13 | **0,020** |
| dedos da mão direita (erro médio, 0..1) | 0,058 | **0,034** |
| mão direita aberta/fechada certa | 94,0 % | **96,8 %** |

As duas colunas medem coisas diferentes, porque o alvo do treino mudou. Mesmo assim, o modelo com a mão
medida reproduz as demonstrações bem mais de perto.

## No robô real

| Data | Modelo | Resultado |
|---|---|---|
| 29/09 | WLA base (Dex1) | errava a maçã e levava o braço ao lugar errado (câmeras e garra diferentes das do treino) |
| 01/10 manhã | afinado, ação = comando | **mãos subindo sem parar** (+21 cm em 16 s) |
| 01/10 13:00 | afinado, ação = medida | parado numa cena diferente da do dataset; com a maçã na mão, fechou e levou ao X |
| 01/10 ~13:15 | idem, com a cena como no dataset | **pegou a maçã**; aperto forte demais (o servo da Dex3 desligou) |
| 01/10 13:27 | idem, com força dos dedos limitada | **completou a tarefa** (maçã no X); tronco parado (o executor ainda segurava a cintura) |
| 01/10 tarde | idem, com o tronco seguindo o yaw do modelo | **completou a tarefa**, com o tronco girando |

### 03/11 — v8 12000 no café

Pega a caneca e leva para perto do coador, com a cintura certa, mas **solta ~7 cm alto** e um pouco à direita, com
a mão saindo da imagem da cabeça. Análise completa em [Por que o v8 erra no coador](Por-que-o-v8-erra-no-coador).

## ER-1 como juiz de conclusão

Ver [ER-1](ER-1): uma forma de perguntar e o "apontar" acertaram nos dois casos testados.

## Dezembro — v14 e v15 (café na mesa de pano branco)

| Modelo | Dados | Validação (erro mão dir.) |
|---|---|---|
| v14@6000 | v9 + v13 (cafe2, v9, v7, medido) | 1,82 cm (conjunto do v13); **3,57 cm no Cafe3** |
| **v15@2500** | v14 + Cafe3 (pegar 25 eps, coador 25 eps), partindo do v14 | **2,41 cm no Cafe3** (−33 %), 2,41 cm no Cafe2 (sem esquecer) |

Tato (pressão real × zerada, com a caneca na mão): o v15 muda o fim do movimento em 1,45 cm e os dedos em 0,21 ao tirar
a pressão (v14: 0,88 cm / 0,16); sem contato a diferença é ~0. A pressão reduz o erro de 2,45 para 2,21 cm.

No robô (03/12, v15@2500, ruído 0,3 + semente fixa + trava de fechar): **pega a caneca de primeira, sem ir e vir**; no
coador ainda soltava em y −24 cm — causa: a frase "strainer" (lição 19), já corrigida.

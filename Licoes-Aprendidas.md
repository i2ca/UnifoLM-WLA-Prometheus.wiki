# Lições aprendidas

Cada item é um problema real, de 28/09 a 01/10, com a causa e a correção.

## Dados e treino

1. **A ação tem que ser a mão MEDIDA, não o comando.** O comando da teleoperação ficava 8 a 15 cm acima da
   mão real. O modelo aprendeu "o alvo fica ~10 cm acima", e no robô as mãos subiam sem parar. O conversor
   agora usa a FK das juntas medidas (`--acao medida`). Os dedos continuam com o comando.
2. **50 episódios numa cena só não generalizam.** Com a caixa mais perto e a maçã encostada na mão, o modelo
   ficou parado: previu ~0 cm por mais de 50 consultas. Com a cena montada como no dataset, ele pegou a maçã.
   Varie os objetos de 10 a 20 cm e comece sempre da mesma pose.
3. **Confira o hardware antes de gravar.** O pitch do punho esquerdo (junta 20) esteve travado em 0,32 rad
   **em todos** os episódios da maçã. O modelo aprende a mão esquerda torta.
4. **Disco:** cada checkpoint completo tem 12,5 GB e um treino salva 4 deles. Use o `/data`, não a home.
5. **O `mse_score` do log é ruído:** ele é calculado em 4 amostras. Avalie com `avalia_checkpoints_wla.py`
   (~400 trechos fixos).
6. **O modelo afinado esquece as tarefas da Unitree.** O modelo base continua intacto (servidor `:8600`).
   Para várias tarefas, treine um modelo só com todos os datasets.

## Robô

7. **A força dos dedos derrubava o servo.** O modelo pede "fechar até o limite", e com a maçã no meio o motor
   ficava empurrando com tudo até a Dex3 desligar, e era preciso reiniciar o robô. Agora o alvo fica a no
   máximo 0,25 rad da posição medida, com kp 0,5.
8. **Calor da cintura:** os braços estendidos fazem ~13 Nm no pitch. Use o guindaste e vigie a temperatura no painel.
9. **"Coluna reta" que não era:** a trava antes só amortecia (alvo = posição medida a cada ciclo).
   `cintura_reta: true` põe o alvo em 0.
10. **Braços no "L" ao começar a gravar:** a teleop começava com todas as juntas em 0 (no G1, cotovelo a 90°).
    Agora ela começa da pose medida.
11. **Robô "morrendo" ao salvar:** o laço de controle parava no `save_episode`. Pior: o salvar disparava duas
    vezes, a segunda matava o episódio seguinte vazio e o erro derrubava o programa, que soltava as mãos.
    Ver [Teleop e gravação](Teleop-e-Gravacao).
12. **Tronco parado:** o modelo pedia até 0,25 rad de yaw da cintura, mas o executor segurava a cintura. Agora
    ele segue o yaw (`--cintura yaw`).
13. **ZED:** no modo HD vinham ~12 % de quadros corrompidos (use VGA mais o descarte). Ela também pode não
    aparecer no boot (`reenumera_zed.sh`) e precisa de um hub USB3.
14. **`pkill -f` por ssh se mata:** o padrão aparece na própria linha de comando. Use `[x]yz` no padrão.

## Execução

15. **Só o delta do modelo, sobre a pose comandada:** o braço cede sob o kp limitado. Medir o "peso" a cada
    consulta transformava atraso em erro, e a mão foi parar no rosto. Hoje há um integrador, só com o braço parado.
16. **Caixa de segurança dentro da IK, não depois:** cortar junta por junta depois da IK fazia o punho
    compensar, o "jab" do braço esquerdo.
17. **FOV da câmera da cabeça:** o dataset viu ~90 a 100°. O recorte 4:3 da ZED dava 73°, um zoom de 1,5 vez.
    Por isso existe o enquadramento `largo`.
18. **ER-1 concorda com a pergunta:** teste cada pergunta nos dois casos (ver [ER-1](ER-1)).

## Dezembro (v14/v15 no café)

19. **A frase da tarefa tem que ser a do dataset certo.** O botão "caneca → coador" mandava "coffee **strainer**", a
    frase do dataset antigo `copo_no_coador` (mesa antiga, solta em y −24 cm). Os datasets novos usam "coffee
    **dripper**" (solta em y −10 cm). O modelo obedecia à frase e soltava a caneca 14 cm antes do coador. Agora todas as
    cabines mandam "Place the white mug under the coffee dripper."
20. **Trecho vencido = mão parada.** O trecho dura 1,5 s (30 passos a 20 Hz); se a consulta leva ≥ 1,5 s, o executor
    descarta todos os passos e a mão para. Em 03/12 o Whisper do microfone da cabine do ER-1 transcrevia ruído sem
    parar (330 % de CPU) e a consulta foi de 0,8 para 1,5 s. Durante testes do WLA: `cabine_er1.py --ouvido 0`.
21. **O modelo decide do zero a cada consulta.** Sem memória (o WLA só vê o instante atual), perto da caneca ele
    alternava "fecha e sobe" / "abre e avança" a cada 0,8 s. Correções: `--semente-fixa 1234` e ruído 0,3 no servidor,
    e a trava de fechar (`--segura-fechada 2`) no executor.
22. **O fim de uma etapa é o começo da outra.** O "pegar" terminava com a caneca a 35 cm de altura e fora da imagem; as
    demonstrações do "colocar" começam a 22 cm. O executor agora leva a caneca até a partida do colocar
    (`--colocar-partida-cm 29 -33 22`) antes de passar ao modelo; nas gravações novas, levante só ~10 cm e mantenha o
    objeto na imagem.
23. **Varie o alvo nas gravações.** No `cafe3_02` o coador nunca saiu do lugar (±1 cm): o modelo decora a posição em vez
    de olhar a imagem. Grave parte dos episódios com o alvo deslocado 5–10 cm.

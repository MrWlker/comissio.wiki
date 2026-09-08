# Decisões de Projeto

Cada decisão com a **alternativa descartada** e o motivo. É isto que sustenta a defesa quando o
júri perguntar *"existe alguma solução mais simples?"*.

Versão completa em
[`docs/DECISOES.md`](https://github.com/MrWlker/comissio/blob/main/docs/DECISOES.md).

---

## D1 · O problema é o canal de saída, não o Kássio

Tratar o projeto como questão de **canal de comunicação**, não de adaptação pessoal. Ele ouve e
compreende o rádio perfeitamente; o que está quebrado é o caminho de volta.

É a leitura que separa engenharia de assistencialismo, e é a que o enunciado pede ao falar em
*"descobrir por que determinado ambiente dificulta que uma pessoa capaz realize seu trabalho"*.

**Consequência:** toda a solução se organiza em torno de produzir mensagem por **seleção** — não
em torno de "ajudar" o usuário.

## D2 · A mensagem continua saindo como voz no rádio

**Descartado:** só texto, num app que toda a equipe teria de instalar e olhar.

Se a equipe precisasse mudar de ferramenta para conversar com ele, o sistema criaria uma
segregação — violaria o princípio 1 e, na prática, seria abandonado na obra. Quem está de rádio
na mão continua usando rádio.

## D3 · Botoeira industrial de 22 mm, não touchscreen

**Descartado:** só tablet; botões impressos em 3D sob medida.

Alvo grande, força baixa, funciona com luva, resiste a lavagem, é peça de almoxarifado e
qualquer eletricista já sabe usar. **Um botão sob medida seria, por definição, "o aparelho do
Kássio".**

## D4 · Entrada P2 para acionador adaptativo

Um jack de 3,5 mm em paralelo + modo varredura na IHM. É o que torna o princípio 2 verificável
em vez de retórico: a interface deixa de presumir qual movimento a pessoa consegue fazer.

**Custa ~R$ 6 e uma função no firmware** — e essa proporção é a melhor resposta à pergunta 7 do
júri.

## D5 · Token de fala — a barreira organizacional é problema de projeto

**Descartado:** treinamento de equipe / cartaz de boas práticas.

Os três comportamentos que o enunciado descreve dependem todos da **ambiguidade** sobre se a
resposta está vindo. Um estado de sistema com contagem regressiva remove a ambiguidade; um
cartaz não. E boa parte da interrupção é involuntária, o que torna a solução técnica a adequada.

→ [Token de Fala](Token-de-Fala)

## D6 · O sistema é administrativo, nunca de segurança

**Descartado:** vender o B5 como botão de emergência, que soaria mais impressionante.

Um ESP8266 não é hardware de segurança. Prometer função de segurança sem a ABNT NBR IEC 61508 /
61511 é o caminho mais rápido para *"reprovado tecnicamente"*. Assumir o limite antes de ser
perguntado vale ponto no critério de argumentação.

## D7 · Nunca presumir entrega

Sem confirmação, o usuário é avisado em três canais (LED âmbar, vibração dupla, estado na tela)
e o evento vai para buffer local.

Se ele acreditasse ter comunicado algo que não chegou, teríamos **criado** um risco novo —
exatamente a pergunta 3 do júri. **Falha silenciosa é pior que falha visível.**

## D8 · Reconhecimento de voz (ASR) foi descartado

Modelos de reconhecimento são treinados majoritariamente em fala típica e **degradam justamente
com disartria**. Seria a tecnologia mais sofisticada da apresentação resolvendo o problema
errado — e falharia na demonstração ao vivo.

> **Guardar esta resposta:** é uma das primeiras coisas que um júri sugere.

## D9 · Protótipo em duas peças independentes

A IHM web roda sozinha no navegador; o ESP8266 é uma demonstração paralela, com AP próprio.
Fazer a apresentação depender de hardware subir numa sala de aula é risco desnecessário.

**Ferramenta:** o firmware é PlatformIO, não Arduino IDE — placa, versões de bibliotecas e
sistema de arquivos ficam declarados em arquivo versionado, então `pio run` compila igual em
qualquer máquina.

## D10 · Métricas em vez de opinião

Todo requisito tem critério mensurável, e existe um [plano de verificação](Viabilidade-e-Custo)
com métricas e ensaios de aceitação. É a resposta direta à pergunta 10 do júri.

---

## D11 · A rede é nossa, não da obra

**Descartado:** contar com a rede Wi-Fi industrial da planta.

Porque é factualmente errado no nosso cenário: **comissionamento acontece antes da planta
operar**, e a rede é ela própria um item a ser comissionado.

O que destrava é a observação de que **comissionamento é localizado** — não é preciso cobrir a
planta, é preciso cobrir a área sob teste. Isso transforma um problema inviável num de R$ 600.

→ [A Rede](A-Rede)

## D12 · O cogumelo é preto, não vermelho

**Descartado:** cogumelo vermelho — o que a intuição pede, e o que estava na primeira versão.

A ABNT NBR IEC 60073 reserva o vermelho para emergência; a ABNT NBR ISO 13850 define a parada de
emergência como vermelho sobre fundo amarelo. Um cogumelo vermelho num dispositivo que **não
para nada** cria exatamente o risco que a pergunta 3 do júri procura.

**Custo da correção: zero. Ganho na defesa:** a decisão vira argumento em vez de vulnerabilidade.

→ [Segurança e Limites](Seguranca-e-Limites)

## D13 · Imutabilidade é mecanismo, não adjetivo

**Descartado:** afirmar que o registro "não é editável" e parar por aí.

Com encadeamento por SHA-256, a resposta a *"como vocês garantem?"* é verificável: alterar
qualquer evento passado invalida todos os posteriores, e qualquer pessoa pode recalcular a
cadeia. **Fica no serviço de registro, não no ESP8266** — não se confia a integridade do
documento oficial da obra a uma peça de R$ 25 presa na cintura de alguém.

→ [Registro e Autoria](Registro-e-Autoria)

---

## O que ainda está em aberto

O enunciado premia quem **reconhece limitações**. Estas são as nossas:

- [ ] **Validação com o Kássio.** O projeto partiu do enunciado e da conversa em aula, sem teste
      com o usuário. A primeira coisa numa implantação real seria calibrar as frases
      pré-compostas com ele e com a equipe.
- [ ] **Montar o hardware.** O firmware **compila** (33,6 % da flash, 38,8 % da RAM numa D1
      mini) mas ainda não rodou em placa.
- [ ] **Conferir as edições das normas** no catálogo da ABNT antes de imprimir.
- [ ] **Ensaiar a demonstração ao vivo.** O TTS só existe com o som ligado.

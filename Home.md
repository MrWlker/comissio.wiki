# COMISSIO

**Sistema de comunicação e registro técnico para comissionamento industrial.**

> Projeto Inclusivo 2.0 · Desenho Universal · **Grupo 6 · Desafio 6** — *Kássio no
> Comissionamento Industrial*. Apresentação em 11/09 · Júri: Grupo 1.

---

## O que é

Kássio é técnico de comissionamento e tem paralisia cerebral: dificuldade motora e de fala,
**intelecto preservado**. Ele interpreta P&ID, analisa sinais de campo e decide tecnicamente se
uma malha está aprovada ou reprovada.

O que ele não consegue fazer é o que a planta escolheu como meio de trabalho: falar num rádio
comprimido e ruidoso, e escrever à mão numa prancheta, em pé, sem apoio.

O COMISSIO substitui o par **"rádio + prancheta"** pelo par **"botoeira + registro digital
assinado"**. A mensagem dele deixa de ser produzida pela *fala* e passa a ser produzida por
*seleção* — mas continua chegando à equipe **como voz no rádio**. E vira registro assinado com
matrícula e carimbo de tempo, no ato.

---

## A tese, em uma frase

> **O canal quebrado é o de saída, não o Kássio.**

Ele ouve, lê e decide normalmente. O canal de entrada está íntegro. O que o exclui é uma planta
inteiramente digital ainda coordenar seus testes por voz e registrar em papel — **duas escolhas
de projeto, não uma condição médica**.

Essa distinção organiza todo o resto: não construímos um tradutor para o Kássio, construímos um
canal de saída que não depende da fala.

---

## Por onde começar

Depende do que você veio fazer aqui.

| Se você quer… | Vá para |
|---|---|
| Entender o trabalho como o professor pediu | **[O Desafio](O-Desafio)** |
| Ver o raciocínio de engenharia, do problema à solução | **[Compreensão do Usuário](Compreensao-do-Usuario)** → **[Barreiras](Diagnostico-das-Barreiras)** → **[Requisitos](Requisitos)** |
| Entender como o sistema funciona | **[Arquitetura](Arquitetura)** |
| Montar o hardware | **[A Botoeira](A-Botoeira)** |
| Saber por que cada escolha foi feita | **[Decisões de Projeto](Decisoes-de-Projeto)** |
| Se preparar para a defesa | **[Perguntas do Júri](Perguntas-do-Juri)** |
| Rodar o projeto na sua máquina | **[Como Rodar](Como-Rodar)** |

---

## As três peças que sustentam o projeto

### 🎛 A botoeira que qualquer eletricista já sabe usar

Cinco botoeiras industriais de 22 mm num ESP8266. Alvo grande, força baixa, funciona com luva,
resiste a lavagem — e é peça de almoxarifado, não item sob medida. Confirmação redundante em
LED, buzzer e vibração, percebida a 95 dB e sob protetor auricular. Uma entrada P2 aceita
qualquer acionador adaptativo de mercado, e é ela que torna o *uso flexível* verificável em vez
de retórico.

→ **[A Botoeira](A-Botoeira)**

### 💬 O token de fala

A peça menos eletrônica e a mais importante. Um botão põe o canal no estado *"Kássio está
compondo, aguardem"*, com temporizador visível para todos. Completar a frase de alguém,
interromper e redirecionar a pergunta dependem todos da **ambiguidade** sobre se a resposta está
vindo. Um estado de sistema com contagem regressiva remove a ambiguidade; um cartaz de boas
práticas não.

→ **[Token de Fala](Token-de-Fala)**

### 🔗 O registro que não aceita ser reescrito

Log `append-only` em que cada evento carrega o **SHA-256 do anterior**. Alterar ou remover
qualquer registro passado invalida todos os hashes seguintes, e a quebra é detectável por
recálculo. É o que faz a autoria técnica dele resistir ao tempo — e o que transforma "imutável"
de adjetivo em propriedade verificável.

→ **[Registro e Autoria](Registro-e-Autoria)**

---

## A pergunta que decide se o projeto acertou

O enunciado pede que todo grupo responda:

> **A solução deveria continuar existindo se o Kássio deixasse a empresa?**

A resposta do COMISSIO é **sim** — e é por isso que ele é Desenho Universal e não adaptação
individual. Cada característica resolve um problema que a equipe inteira já tem: o "repete aí"
constante num ambiente de 90 dB, a digitação posterior da prancheta, o erro de transcrição
descoberto só na partida da planta, a subida em escada para ler um instrumento.

→ **[Benefícios para Outros](Beneficios-para-Outros)**

---

## Limite de escopo

O COMISSIO é um sistema **administrativo** de comunicação e registro. Não aciona, não intertrava
e não para equipamento; não possui classificação SIL; não substitui parada de emergência.

Essa separação é deliberada, não uma limitação envergonhada: acessibilidade **não pode** ser
obtida às custas de segurança funcional, e um ESP8266 não é hardware de segurança.

→ **[Segurança e Limites](Seguranca-e-Limites)**

---

*Repositório: [github.com/MrWlker/comissio](https://github.com/MrWlker/comissio) ·
Código sob [MIT](https://github.com/MrWlker/comissio/blob/main/LICENSE) ·
Documentação sob [CC BY 4.0](https://github.com/MrWlker/comissio/blob/main/LICENSE-DOCS)*

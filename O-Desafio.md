# O Desafio

O que o professor pediu, e contra o que este trabalho é avaliado.
A transcrição integral está em
[`docs/ENUNCIADO.md`](https://github.com/MrWlker/comissio/blob/main/docs/ENUNCIADO.md); o Word
original está versionado ao lado dela.

---

## Desenho Universal — a pergunta certa

> Um bom projeto não pergunta *"como adaptar uma pessoa a este sistema?"*.
> Pergunta: **"como projetar este sistema para que diferentes pessoas possam utilizá-lo com
> segurança, autonomia e eficiência?"**

Na engenharia, Desenho Universal não é adaptação para pessoas com deficiência. É considerar a
diversidade humana **desde as etapas iniciais do projeto**.

## Kássio

Kássio é estudante e possui paralisia cerebral, com dificuldades motoras significativas que
afetam movimentação, coordenação e fala. **Sua capacidade intelectual encontra-se preservada.**

- Dificuldade de movimentação **não** significa dificuldade de raciocínio.
- Dificuldade de fala **não** significa dificuldade de compreensão.
- Tempo maior para executar uma ação **não** significa incapacidade de decidir.

Um dos objetivos declarados da atividade é discutir como avaliações precipitadas sobre a
capacidade de uma pessoa criam barreiras tão significativas quanto as do ambiente físico.

## A regra fundamental

> Kássio possui capacidade intelectual e conhecimento técnico compatíveis com a função
> profissional apresentada. **Soluções que simplesmente transfiram suas responsabilidades para
> outra pessoa não serão consideradas soluções inclusivas.**

Não vale: outro funcionário opera por ele; um auxiliar executa as atividades manuais; ele apenas
acompanha enquanto outra pessoa realiza os procedimentos.

## Desafio 6 — o nosso

> Kássio integra uma equipe responsável pelo comissionamento de uma nova planta automatizada.
> Durante os testes ele precisa acompanhar sinais, interpretar diagramas, registrar informações e
> comunicar continuamente as condições encontradas aos profissionais que estão em diferentes
> pontos da instalação. Em algumas situações essa comunicação precisa ser rápida.
>
> **Desafio:** desenvolver um sistema de comunicação e registro técnico que permita a
> participação efetiva de Kássio no processo de comissionamento. O projeto deverá **reduzir a
> dependência exclusiva da comunicação oral sem retirar de Kássio a responsabilidade técnica
> pelas informações transmitidas.**

A dificuldade está no *sem*. As duas metades brigam: é fácil resolver a comunicação destruindo a
autonomia (põe um colega para falar por ele), e é fácil preservar a autonomia sem resolver a
comunicação (não faz nada). O trabalho é fazer as duas ao mesmo tempo.

---

## As cinco etapas da metodologia

| Etapa | O que exige | Onde está |
|---|---|---|
| **1. Compreensão do usuário** | Entender o que realmente interfere *nesta* atividade — e declarar o que está sendo presumido sem evidência | [Compreensão do Usuário](Compreensao-do-Usuario) |
| **2. Diagnóstico das barreiras** | Identificar o problema antes da solução | [Diagnóstico das Barreiras](Diagnostico-das-Barreiras) |
| **3. Requisitos de projeto** | Requisitos ligados diretamente às barreiras | [Requisitos](Requisitos) |
| **4. Desenvolvimento da solução** | A proposta técnica | [Arquitetura](Arquitetura) |
| **5. Validação pelo Desenho Universal** | Analisar a proposta segundo os sete princípios | [Desenho Universal](Desenho-Universal) |

---

## Como a nota é composta

O trabalho vale **5,0 pontos**, distribuídos assim:

| Critério | Pontos | Observação do enunciado |
|---|---:|---|
| Diagnóstico e identificação das barreiras | 0,50 | *Não serão valorizadas dificuldades presumidas sem justificativa* |
| Aplicação do Desenho Universal | 0,75 | *Não basta apresentar os princípios teoricamente* |
| **Qualidade técnica da solução** | **1,00** | *Solução visualmente interessante mas tecnicamente inviável não recebe pontuação máxima* |
| Autonomia proporcionada ao usuário | 0,75 | *Transferir atividades para outro profissional causa **redução significativa*** |
| Representação técnica ou protótipo | 0,75 | *Não é necessário desenvolver equipamentos industriais completos* |
| Segurança e viabilidade | 0,75 | *Demonstrar que o grupo considerou falhas, limitações, implantação e custos* |
| Argumentação e defesa técnica | 0,50 | *Os integrantes devem **reconhecer eventuais limitações*** |

Repare que **qualidade técnica, autonomia e segurança somam 2,5** — metade da nota. É por isso
que este projeto insiste tanto em [limite de escopo](Seguranca-e-Limites) e em
[critérios mensuráveis](Viabilidade-e-Custo).

## O que NÃO conta como boa solução

- Transferir permanentemente a atividade de Kássio para outro trabalhador.
- Impedi-lo de realizar uma função apenas pela existência de uma limitação motora.
- Propor soluções sem compreender previamente a necessidade do usuário.
- Criar uma adaptação que aumente significativamente os riscos.
- **Usar tecnologia apenas para tornar a apresentação visualmente mais sofisticada.**
- Presumir incapacidade intelectual a partir das dificuldades motoras ou de comunicação.

---

## O produto final e o júri

Não é aceita apresentação composta exclusivamente por texto e slides: é exigida ao menos uma
**representação concreta** — protótipo, modelo de IHM, software, diagrama, simulação. Este
projeto entrega [IHM funcional, firmware, diagramas e slides](Como-Rodar).

São **15 minutos de apresentação e 10 de defesa**, com um grupo julgador atuando como banca
técnica. Durante a defesa, **qualquer integrante pode ser questionado** — o professor e o júri
podem dirigir perguntas a membros específicos para verificar domínio individual.

O veredito é **Aprovado (5,0)**, **Aprovado com ressalvas (3,0)** ou **Reprovado tecnicamente
(1,0)**, este último exigindo justificativa técnica.

→ As dez perguntas que o júri pode explorar, com as respostas preparadas, estão em
**[Perguntas do Júri](Perguntas-do-Juri)**.

---

## A mensagem final do enunciado

> Neste projeto, vocês não estarão tentando descobrir aquilo que Kássio não consegue fazer. O
> desafio da engenharia será descobrir **por que determinado ambiente, equipamento ou processo
> dificulta que uma pessoa capaz realize seu trabalho**.
>
> Uma limitação humana pode ser permanente. Uma barreira criada por um projeto não precisa ser.

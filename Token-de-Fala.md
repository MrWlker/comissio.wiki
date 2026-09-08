# Token de Fala

> A peça menos "eletrônica" do projeto, e a mais importante. É ela que ataca a barreira
> **[B4](Diagnostico-das-Barreiras)** — a organizacional.

---

## O problema

O enunciado descreve três comportamentos:

> *"Alguns colegas **completam suas frases**, **interrompem** sua comunicação ou **direcionam
> perguntas a outro profissional** antes de aguardarem sua resposta."*

O efeito é o que o desafio proíbe explicitamente: **a responsabilidade técnica migra de fato
para outra pessoa**, mesmo que o crachá continue sendo o dele. Ele vira espectador da própria
função.

E há uma sutileza que muda a solução: **boa parte dessa interrupção é involuntária, não má-fé**.
Num canal de rádio half-duplex, silêncio é ambíguo — pode significar "estou pensando", "não
ouvi", "estou ocupado" ou "acabei". Quem está do outro lado preenche o silêncio porque não tem
como saber.

## O insight

> Os três comportamentos dependem da **mesma coisa**: a ambiguidade sobre se a resposta está
> vindo ou não.

Ambiguidade não é problema de educação. É problema de **projeto** — e tem solução técnica.

## A solução

Um botão dedicado (**B3**, azul, um toque). Ao ser pressionado, o sistema anuncia no canal — em
texto **e em voz sintetizada no rádio**:

> **"Kássio está compondo — aguardem."**

E marca o canal como reservado por até **20 segundos**, com temporizador regressivo visível para
todos.

Enquanto o token está ativo, a equipe tem a informação **explícita** de que há uma resposta
vindo, e quanto tempo falta. Não é uma regra de etiqueta pendurada num cartaz: é um **estado do
sistema**, visível, com contagem regressiva.

Acabando a ambiguidade, acaba o motivo para responder por ele.

---

## Por que não treinamento de equipe

**Alternativa descartada:** treinar a equipe / afixar um cartaz de boas práticas.

Três motivos:

1. **Não escala.** Uma obra tem rotatividade alta, terceirizados, gente que chega no meio.
   Treinamento se dilui; um estado de sistema, não.
2. **Não resolve o involuntário.** Quem interrompe por não saber que a resposta está vindo não
   precisa de repreensão, precisa de informação.
3. **Depende de outras pessoas se comportarem.** O enunciado pede autonomia. Uma solução que
   funciona só quando os colegas colaboram não é autonomia — é boa vontade.

O token transfere a solução do comportamento das pessoas para a arquitetura do canal. É a
diferença entre pedir e projetar.

---

## Detalhes de implementação

- **Duração:** 20 s (`TOKEN_MS` no firmware). Calibrado para uma frase composta por seleção em
  dois toques, com folga.
- **Liberação automática** ao fim do tempo, ou **imediata** quando ele envia a mensagem — o
  token não fica ocupando o canal à toa.
- **LED azul** enquanto ativo, então ele sabe sem olhar a tela.
- Sai **também por voz no rádio**, não só em texto. Quem está de rádio na mão — que é a maioria
  da equipe — recebe o aviso sem precisar de aplicativo nenhum.

---

## O argumento de defesa

Este é o ponto do projeto que costuma surpreender uma banca técnica, porque é onde fica mais
claro que o grupo entendeu o enunciado:

> **Nem toda barreira se resolve com peça mecânica — mas nem por isso ela deixa de ser problema
> de projeto.**

O enunciado do Desafio 10 diz literalmente que *"nem todas as barreiras podem ser resolvidas
através de alterações físicas"*. O token de fala é a demonstração de que uma barreira
organizacional pode, sim, ter uma resposta de engenharia — desde que se identifique corretamente
o mecanismo que a sustenta.

Ver também: [Decisões de Projeto](Decisoes-de-Projeto) · D5

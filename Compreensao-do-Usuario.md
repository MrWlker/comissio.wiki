# 1 · Compreensão do Usuário

> Etapa 1 da metodologia. Somente as características que interferem **nesta** atividade — não é
> uma apresentação sobre paralisia cerebral.

---

## O que Kássio executa normalmente

- Interpreta P&ID, folha de malha, lista de I/O e lógica de intertravamento.
- Analisa sinais e diagnostica a causa de uma malha reprovada.
- **Decide** tecnicamente pela aprovação ou reprovação — a responsabilidade técnica é dele.
- Opera software, lê telas, escolhe opções em interfaces com alvos adequados.
- **Ouve e compreende** perfeitamente o rádio e a equipe. O canal de entrada está íntegro.

## O que apresenta dificuldade

| Atividade | Por quê |
|---|---|
| Escrever à mão na prancheta, em pé, sem apoio | Exige motricidade fina **e** estabilização postural ao mesmo tempo |
| Digitar em teclado de notebook em campo | Alvos pequenos, movimento repetitivo e preciso |
| Segurar o rádio e manter o PTT pressionado | Pressão sustentada precisa, com a outra mão ocupada |
| Falar no rádio de forma inteligível | Disartria + ruído de planta (85–95 dB) + compressão de áudio do rádio |
| Responder em poucos segundos numa troca rápida | O tempo de articulação é maior; sob pressão, piora |
| Subir escada ou plataforma para ler um instrumento elevado | Mobilidade reduzida |

## Formas de comunicação

Fala funcional, porém com inteligibilidade reduzida — e o problema **se agrava exatamente no
canal de rádio**, que é comprimido, half-duplex e usado em ambiente ruidoso. Seleção em
interface com alvos grandes é totalmente viável. Escuta e leitura: preservadas.

---

## O que o grupo se recusa a presumir

O enunciado é explícito: *"não serão valorizadas dificuldades presumidas sem justificativa"*.
Esta lista existe porque presumir a mais é tão errado quanto presumir a menos.

| ❌ Não vamos presumir | Por quê |
|---|---|
| Que ele não consegue decidir rapidamente | Tempo de **fala** ≠ tempo de **decisão** |
| Que ele não pode assinar tecnicamente o teste | Nada na condição dele impede isso |
| Que ele precisa de acompanhante permanente | Seria justamente o que o enunciado proíbe |
| Que ele não entende o rádio | **O canal quebrado é o de saída, não o de entrada** |
| Que ele não pode ir a campo | A limitação é de acesso vertical, não de presença |

Essa distinção é a base de tudo:

> **Não construímos um tradutor para Kássio. Construímos um canal de saída que não depende da
> fala.**

---

## O cenário

Comissionamento é a fase em que cada malha de instrumentação e controle é testada ponta a ponta,
antes da planta entrar em operação: força-se um sinal no campo, confere-se o valor no CLP/DCS,
verifica-se o atuador, e o resultado é registrado numa folha de teste de malha (*loop test
sheet*) que depois vira documento oficial de entrega ao cliente.

As atividades de Kássio nesta fase:

- acompanhar sinais de campo (4–20 mA, contatos, termopares, encoders);
- interpretar diagramas P&ID, folhas de malha e listas de I/O;
- decidir tecnicamente se a malha está aprovada ou reprovada;
- registrar cada resultado com tag, valor, hora e responsável;
- comunicar continuamente as condições encontradas a profissionais espalhados pela planta.

É, por natureza, uma atividade **síncrona e distribuída**: as pessoas estão longe umas das
outras e dependem de comunicação em tempo real para coordenar cada teste. É essa combinação —
distância + urgência + ruído — que transforma a dificuldade de fala em exclusão.

---

## Uma limitação que assumimos

O projeto partiu do enunciado e da conversa em aula, **sem teste com o usuário**. É uma
limitação real do trabalho e não adianta disfarçar: a primeira coisa a fazer numa implantação
seria calibrar as frases pré-compostas com ele e com a equipe.

O que fizemos em vez de fingir validação foi projetar de modo que cada escolha possa ser
**verificada** — todo requisito tem critério mensurável e existe um
[plano de ensaios](Viabilidade-e-Custo).

**Próximo:** [2 · Diagnóstico das Barreiras](Diagnostico-das-Barreiras)

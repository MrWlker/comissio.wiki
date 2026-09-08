# 2 · Diagnóstico das Barreiras

> Etapa 2. O projeto não começa pela solução: primeiro precisa ficar claro qual problema está
> sendo resolvido.

---

## As sete barreiras

| # | Classe | Barreira | Evidência no cenário |
|---|---|---|---|
| **B1** | Comunicacional | O canal oficial de coordenação é **oral, síncrono e half-duplex** (rádio). A compressão do rádio e o ruído de 85–95 dB destroem justamente a inteligibilidade da fala disártrica. | *"precisa comunicar continuamente… em algumas situações essa comunicação precisa ser rápida"* |
| **B2** | Motora / ergonômica | O **registro é manuscrito** em prancheta, em pé, frequentemente sem apoio. Exige motricidade fina e estabilização postural ao mesmo tempo. | *"registrar informações"* |
| **B3** | Operacional | O ritmo do *loop test* é de **segundos** (*"força 50 %… chegou?"*). O atraso na resposta faz a equipe seguir sem ele. | *"essa comunicação precisa ser rápida"* |
| **B4** | Organizacional | Colegas completam frases, respondem por ele ou perguntam a quem está ao lado. Resultado: **a responsabilidade técnica migra de fato para outra pessoa**, mesmo que o crachá continue sendo o dele. | premissa do desafio |
| **B5** | Tecnológica | Papel → digitação posterior → retrabalho, erro de transcrição, rastreabilidade fraca, sem assinatura eletrônica. Isso **atrasa todo mundo**, não só ele. | *"registrar informações"* |
| **B6** | Física | Instrumentos em plataformas, escadas e painéis acima de 1,60 m. | *"profissionais em diferentes pontos da instalação"* |
| **B7** | Segurança | Se ele precisar interromper o teste imediatamente, hoje o único caminho é **falar no rádio** — o canal mais lento que ele tem. | consequência de B1 + B3 |

---

## O problema central

> O comissionamento moderno já é uma atividade de **informação**, mas a planta ainda coordena
> por **voz** e registra em **papel**. Essas duas escolhas de projeto — não a condição do
> Kássio — são o que o exclui.

Repare que B2 e B5 não são barreiras "dele". Escrever em pé numa prancheta é ruim para
qualquer técnico; digitar depois o que já foi escrito é desperdício para a obra inteira. Ele
apenas é quem sente primeiro.

Essa é a diferença entre uma adaptação e Desenho Universal, e é o que sustenta a resposta em
[Benefícios para Outros](Beneficios-para-Outros).

---

## B4 merece atenção especial

As outras seis barreiras são físicas ou tecnológicas. B4 é **organizacional** — é o
comportamento das pessoas ao redor, descrito no próprio enunciado:

> *"determinadas pessoas demonstram impaciência diante de sua dificuldade de fala. Alguns
> colegas completam suas frases, interrompem sua comunicação ou direcionam perguntas a outro
> profissional antes de aguardarem sua resposta."*

É tentador tratar isso como problema de educação, a ser resolvido com treinamento ou um cartaz
de boas práticas. O projeto discorda: os três comportamentos dependem da mesma coisa — a
**ambiguidade** sobre se a resposta está vindo ou não. E boa parte da interrupção é
involuntária, não má-fé.

Ambiguidade é problema de projeto, e tem solução técnica.

→ **[Token de Fala](Token-de-Fala)**

---

## Rastreabilidade

Nenhuma barreira fica sem requisito, e nenhum requisito existe sem barreira:

| Barreira | Requisitos que a atacam |
|---|---|
| B1 · rádio inacessível | R2, R9 |
| B2 · registro manuscrito | R1, R5 |
| B3 · ritmo de segundos | R2, R5 |
| B4 · apropriação da fala | **R3** |
| B5 · papel e retrabalho | R1, R3 |
| B6 · instrumentos elevados | R6 |
| B7 · interromper o teste | **R4** |

**Próximo:** [3 · Requisitos](Requisitos)

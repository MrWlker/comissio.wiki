# 3 · Requisitos de Projeto

> Etapa 3. Cada requisito responde a uma barreira identificada, e cada um tem **critério
> verificável** — não "deve ser fácil de usar", mas um número que alguém pode medir.

---

## R1 – R11

| Req | Requisito | Critério verificável | Barreira |
|---|---|---|---|
| **R1** | Registrar o resultado de uma malha com **um único acionamento** | 1 toque/botão; alvo ≥ 22 mm; força < 3 N; zero escrita manual | B2 |
| **R2** | Emitir mensagem técnica à equipe **sem depender da fala** | entrega ponta a ponta ≤ 2 s, medida | B1, B3 |
| **R3** | **Preservar a autoria técnica** | matrícula + carimbo de tempo em todo evento; log `append-only` **encadeado por hash** — alterar um registro passado quebra a cadeia e é detectável | B4 |
| **R4** | Canal de **prioridade** para interromper o teste | 1 acionamento; cogumelo 40 mm **preto** (nunca vermelho — ABNT NBR IEC 60073); confirmação tátil; ≤ 2 s | B7 |
| **R5** | Dispensar teclado alfanumérico na tarefa de campo | ≥ 90 % das mensagens do comissionamento cobertas por frases pré-compostas | B2, B3 |
| **R6** | Operável **sentado, em pé ou em cadeira de rodas** | comandos na faixa de alcance de 0,80 m a 1,20 m (ABNT NBR 9050) | B6 |
| **R7** | À prova de **acionamento involuntário** | debounce 50 ms; confirmação em dois tempos para ações críticas; desfazer em 10 s | segurança |
| **R8** | Funcionar **sem nenhuma infraestrutura de rede da obra** | o sistema traz a própria rede; buffer local e sincronização posterior | viabilidade |
| **R9** | Feedback **multissensorial** de confirmação | visual (LED) + sonoro (buzzer) + tátil (vibração) + texto na tela | B1 |
| **R10** | Não ser "o aparelho do Kássio" | qualquer técnico usa o mesmo dispositivo, e o relatório gerado é o documento oficial da obra | Desenho Universal |
| **R11** | **Não interferir** em nenhuma função de segurança da planta | sistema administrativo; rede segregada, **sem rota para o DCS** | segurança |

---

## Os três que carregam o projeto

### R3 — preservar a autoria técnica

É o requisito que responde à frase central do desafio: *reduzir a dependência da comunicação
oral **sem retirar dele a responsabilidade técnica***. Sem R3, qualquer solução de comunicação
resolveria metade do problema e pioraria a outra.

Ele se materializa em três coisas: matrícula em cada evento, log que não aceita edição, e
[encadeamento por hash](Registro-e-Autoria) que torna a adulteração detectável.

### R10 — não ser "o aparelho do Kássio"

É o requisito que separa Desenho Universal de adaptação. Ele proíbe, por construção, o "modo
especial": o dispositivo é da equipe, usa componente de almoxarifado, e o documento que gera é
o oficial da obra — não um relatório paralelo.

### R11 — não interferir

É o requisito que impede a solução de criar um risco novo. Ele não é uma promessa de intenção:
a rede do COMISSIO é **fisicamente segregada** da rede de controle, sem rota para o DCS. Ver
[Segurança e Limites](Seguranca-e-Limites).

---

## Por que os números são requisitos e não preferências

Os parâmetros de interação do firmware **não** são valores arbitrários que alguém escolheu no
olho:

| Parâmetro | Valor | De onde vem |
|---|---:|---|
| `DEBOUNCE_MS` | 50 ms | R7 — anti-repique; abaixo disso um contato sujo gera evento duplicado |
| `ARM_MS` | 1500 ms | R7 — janela de confirmação do B2; reprovar gera retrabalho para a equipe inteira |
| `HOLD_MS` | 800 ms | R4/R7 — pressão longa do cogumelo; encostão acidental não dispara |
| `TOKEN_MS` | 20 000 ms | R3/B4 — tempo do token de fala, calibrado para uma frase composta por seleção |
| `SCAN_MS` | 1400 ms | R5 — passo da varredura por acionador único |

Alterar qualquer um deles exige atualizar
[`docs/MEMORIAL.md`](https://github.com/MrWlker/comissio/blob/main/docs/MEMORIAL.md) e
[`docs/HARDWARE.md`](https://github.com/MrWlker/comissio/blob/main/docs/HARDWARE.md) junto —
senão a defesa passa a contradizer o protótipo.

**Próximo:** [4 · Arquitetura](Arquitetura)

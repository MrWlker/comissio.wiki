# A Botoeira

Camada 1 do sistema: um ESP8266 com cinco botoeiras industriais, feedback em três canais físicos
e uma entrada para acionador adaptativo. Documentação completa em
[`docs/HARDWARE.md`](https://github.com/MrWlker/comissio/blob/main/docs/HARDWARE.md).

---

## Por que botoeira industrial e não touchscreen

**Alternativas descartadas:** só tablet; botões impressos em 3D sob medida.

Alvo grande, força baixa, funciona com luva, resiste a lavagem, é peça de almoxarifado e
**qualquer eletricista já sabe usar**. Uso equitativo começa em escolher o componente que a
planta já tem — um botão sob medida seria, por definição, "o aparelho do Kássio".

---

## Pinagem (Wemos D1 mini / NodeMCU)

| Função | Pino | GPIO | Componente |
|---|---|---|---|
| B1 **APROVAR** | D1 | 5 | botoeira 22 mm verde, contato NA |
| B2 **REPROVAR** | D2 | 4 | botoeira 22 mm vermelha, NA |
| B3 **TOKEN DE FALA** | D5 | 14 | botoeira 22 mm azul, NA |
| B4 **CHAMAR EQUIPE** | D6 | 12 | botoeira 22 mm amarela, NA |
| B5 **HOLD DE TESTE** | D7 | 13 | cogumelo 40 mm **preto**, NA |
| AUX acionador adaptativo | D3 | 0 | jack P2 3,5 mm (ponta) |
| LED RGB | D8 | 15 | WS2812B (NeoPixel) |
| Motor de vibração | D0 | 16 | motor moeda 3 V, via BC337 + 1N4148 |
| Buzzer | D4 | 2 | piezo passivo, via BC337 |

Todas as botoeiras usam o **pull-up interno** (`INPUT_PULLUP`): o contato apenas leva o pino ao
GND. Nenhum resistor externo nas entradas.

> ⚠ **GPIO0 (D3, entrada AUX):** o ESP8266 entra em modo de gravação se este pino estiver em
> nível baixo durante o *boot*. Não manter o acionador adaptativo pressionado ao energizar. Numa
> versão de produção, esta entrada passaria por um optoacoplador com atraso de habilitação.

> ⚠ **O diodo 1N4148 em roda-livre no motor é obrigatório.** Sem ele, o pico indutivo do motor
> resseta o ESP8266.

---

## Por que o cogumelo é PRETO

Esta é a correção mais importante que o projeto sofreu, e ela vira argumento na defesa.

A **ABNT NBR IEC 60073** reserva o vermelho para emergência, e a **ABNT NBR ISO 13850** define a
parada de emergência como atuador **vermelho sobre fundo amarelo**, do tipo cogumelo.

Pendurar um cogumelo vermelho no corpo de um técnico, dentro de uma planta, num dispositivo que
**não para nada**, cria um risco previsível:

- alguém aperta esperando um *trip* de processo que não vem;
- ou deixa de procurar a botoeira de emergência verdadeira porque tem uma vermelha mais perto.

Seria uma condição de risco **criada por nós** — exatamente o que a pergunta 3 do júri procura.

**Portanto:** atuador **preto**, gravado `HOLD DE TESTE — NÃO É PARADA DE EMERGÊNCIA`, com
sinalização **âmbar** (condição anormal), nunca vermelha. Se só houver cogumelo colorido no
almoxarifado, use azul — nunca vermelho, nunca sobre fundo amarelo.

**Custo da decisão: zero.** Ver [Decisões de Projeto](Decisoes-de-Projeto) · D12.

---

## Feedback multissensorial

Princípio 4 do Desenho Universal, aplicado. Toda confirmação sai por **três canais físicos ao
mesmo tempo**, porque em planta a pessoa está de protetor auricular, capacete e luva:

| Canal | Cobre |
|---|---|
| **LED RGB** | funciona sem áudio, e sob protetor auricular |
| **Buzzer** | audível mesmo sob protetor, na frequência certa |
| **Vibração** | funciona a 95 dB **e** sob sol forte, quando não se enxerga o LED |
| **Texto na tela** | o registro escrito, para conferência |

| Evento | LED | Buzzer | Vibração |
|---|---|---|---|
| Aprovar | verde | 1200 Hz, 90 ms | 60 ms |
| Reprovar | vermelho | 700 Hz, 180 ms | 60 ms + 60 ms |
| HOLD | âmbar | 500 Hz, 400 ms | 120 ms + 120 ms |
| B2 armado | âmbar-claro | 900 Hz, 60 ms | — |
| **Sem rede** | **âmbar** | 400 Hz, 120 ms | **50 ms + 50 ms** |

A última linha é a mais importante do projeto: quando a entrega **não** é confirmada, o usuário
é avisado em três canais. O sistema nunca presume entrega.

---

## A entrada P2 — o que torna o uso flexível verificável

Um jack de 3,5 mm em paralelo, que aceita qualquer **acionador adaptativo** de mercado: botão de
cabeça, de queixo, de sopro, de pressão. Combinado com o **modo varredura** da IHM (a interface
percorre as opções sozinha e o usuário confirma com um único acionamento), isso significa que
**a interface deixa de presumir qual movimento a pessoa consegue fazer**.

Custa cerca de **R$ 6 e uma função no firmware**. Essa proporção é a melhor resposta à pergunta
7 do júri — *"quanto dessa solução poderia ser aplicada aos demais trabalhadores?"* — porque
mostra que o específico do Kássio é uma fração mínima do sistema.

---

## Lista de materiais

| Qtd | Item | R$ |
|---:|---|---:|
| 1 | Módulo ESP8266 Wemos D1 mini | 25 |
| 4 | Botoeira industrial 22 mm, contato NA | 100 |
| 1 | Botão cogumelo 40 mm **preto**, NA | 40 |
| 1 | LED RGB WS2812B em módulo | 8 |
| 1 | Buzzer piezo passivo 5 V | 4 |
| 1 | Motor de vibração tipo moeda 3 V | 9 |
| 2 | Transistor BC337 + 1 diodo 1N4148 + 2 resistores 1 kΩ | 4 |
| 1 | Jack P2 3,5 mm fêmea de painel | 6 |
| 1 | Caixa IP54 (ABNT NBR IEC 60529) com prensa-cabos | 60 |
| 1 | Etiqueta gravada "não é parada de emergência" | 8 |
| 1 | Powerbank 5 V / 5 000 mAh | 70 |
| — | Cabos, borne, parafusos, alça | 20 |
| | **Total** | **≈ R$ 354** |

---

## Firmware

Projeto **PlatformIO** — [`firmware/`](https://github.com/MrWlker/comissio/tree/main/firmware).

```bash
cd firmware
pio run                # compila
pio run -t upload      # grava
pio device monitor     # 115200
```

Compilado, ocupa **33,6 % da flash** e **38,8 % da RAM** da D1 mini. A placa padrão é a
`d1_mini`; `nodemcuv2` e `d1_mini_pro` já estão configurados.

→ **[Como Rodar](Como-Rodar)**

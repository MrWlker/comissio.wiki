# 4 · Arquitetura

> Etapa 4. Como o sistema é construído — três camadas, e a decisão de rede que sustenta a
> viabilidade de todas elas.

---

## O conceito

Substituir o par **"rádio + prancheta"** pelo par **"botoeira + registro digital assinado"**,
mantendo Kássio como o autor técnico de cada informação.

A mensagem dele deixa de ser produzida pela *fala* e passa a ser produzida por *seleção* — mas
continua chegando à equipe **como voz no rádio**, além de texto na tela. Ninguém precisa mudar
de ferramenta para conversar com ele, e é isso que impede o sistema de virar uma segregação.

![Arquitetura em três camadas](https://raw.githubusercontent.com/MrWlker/comissio/main/diagramas/arquitetura.png)

---

## Camada 1 — Botoeira de campo (ESP8266)

Módulo Wemos D1 mini em caixa IP54, fixável no cinto, na cadeira ou na bancada móvel, com
**botoeiras industriais de 22 mm** — as mesmas de qualquer painel.

| Botão | Cor | Função | Confirmação |
|---|---|---|---|
| B1 | Verde | **APROVAR** malha | 1 toque |
| B2 | Vermelho | **REPROVAR** malha | dois tempos (toque → LED pisca 1,5 s → toque) |
| B3 | Azul | **TOKEN DE FALA** | 1 toque, reserva o canal por 20 s |
| B4 | Amarelo | **CHAMAR EQUIPE** no ponto atual | 1 toque |
| B5 | **Preto**, cogumelo 40 mm | **HOLD DE TESTE** | pressão longa 800 ms |

Mais LED RGB, buzzer, motor de vibração e uma **entrada auxiliar em jack P2 de 3,5 mm** que
aceita qualquer acionador adaptativo de mercado.

→ **[A Botoeira](A-Botoeira)** — pinagem, esquema, BOM e por que o cogumelo é preto

## Camada 2 — IHM web (tablet)

- Lista de malhas carregada da folha de teste; a sequência avança sozinha.
- **Mensagens pré-compostas em dois níveis** (categoria → frase), cobrindo o vocabulário real do
  comissionamento: *"forçar 50 % — 12 mA"*, *"sem continuidade no borne"*, *"válvula não fecha
  totalmente"*, *"pode energizar o painel"*. Dois toques bastam.
- **Modo varredura**: a interface percorre as opções sozinha e o usuário confirma com um único
  acionador — para quem não consegue apontar.
- Alvos ≥ 48 px, alto contraste, sem gesto de arrastar, sem menu suspenso.
- Campo de texto livre disponível — opcional, **nunca obrigatório**.

## Camada 3 — Broker, gateway de voz e registro

Cada evento publicado vai simultaneamente para três destinos:

1. **Tela** dos outros técnicos e da sala de controle;
2. **Voz sintetizada (TTS) no canal de rádio da obra**, prefixada por *"Kássio, malha
   TIT-1201:"* — quem está de rádio na mão não precisa de aplicativo nenhum;
3. **Log `append-only` encadeado por hash**, que gera o *loop test sheet* em PDF assinado por
   ele ao final do dia.

→ **[Registro e Autoria](Registro-e-Autoria)** · **[A Rede](A-Rede)**

---

## O fluxo de um teste de malha

![Fluxo de um teste de malha](https://raw.githubusercontent.com/MrWlker/comissio/main/diagramas/fluxo.png)

1. A IHM mostra a próxima malha da sequência: **FIT-2103**, transmissor de vazão.
2. Kássio aperta **B3** → o canal anuncia *"Kássio na malha FIT-2103, aguardem."*
3. Ele seleciona *"forçar 50 % — 12 mA"* → a sala de controle recebe em **texto e voz** em < 2 s.
4. A sala força o sinal; ele lê o valor no instrumento e confere no display.
5. Valor correto → **B1**: LED verde + vibração + bipe = registrado.
   Valor errado → **B2** em dois tempos, com o motivo pré-composto.
6. O registro entra no log com tag, valor, hora e a **matrícula dele**.
7. Se algo sair do previsto → **B5**: HOLD com prioridade para toda a equipe, em ≤ 2 s.

> **Ponto forte para a defesa:** numa emergência *de teste*, o COMISSIO torna Kássio **mais
> rápido** que um colega falando no rádio. Um botão cogumelo chega antes de qualquer frase —
> para qualquer pessoa.

---

## O que é deliberadamente simples

A parte "cara" do sistema é software rodando num Raspberry Pi. A parte que fica na mão do
usuário são **cinco botões e um vocabulário fechado**. Um sistema tecnicamente complexo não
precisa ter interface complexa — é o princípio 3 do Desenho Universal, aplicado.

**Próximo:** [5 · Desenho Universal](Desenho-Universal)

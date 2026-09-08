# Como Rodar

Tudo que é necessário para levantar o projeto numa máquina limpa.

---

## A IHM e as páginas web

Precisa de **Node 18 ou mais novo**. Nada mais — o servidor não tem dependência nenhuma.

```bash
git clone https://github.com/MrWlker/comissio.git
cd comissio
npm start
```

Sobe em `http://localhost:5173` e abre o navegador sozinho.

```bash
PORT=8080 npm start        # outra porta
npm start -- --no-open     # sem abrir o navegador
```

| Página | O que é |
|---|---|
| `web/ihm.html` | ⭐ **O protótipo funcional** — é o que se demonstra ao vivo |
| `web/defesa.html` | Memorial, roteiro de defesa e respostas do júri |
| `web/index.html` | Índice do repositório |

> **Por que os HTML de `web/` não têm `<html>` nem `<head>`:** são fontes de Artifact — o
> esqueleto é injetado ao publicar. O `serve.js` faz a mesma injeção localmente, então o **mesmo
> arquivo** funciona nos dois lugares sem manter duas versões. Não adicione `<!doctype>` a eles.

---

## O firmware

Projeto **PlatformIO**, não Arduino IDE.

```bash
cd firmware
pio run                # compila
pio run -t upload      # grava na placa
pio device monitor     # monitor serial em 115200
```

No VS Code: instale a extensão **PlatformIO IDE** e abra a pasta **`firmware/`** — não a raiz do
repositório. O PlatformIO procura o `platformio.ini` na pasta que você abriu.

As bibliotecas (WebSockets, PubSubClient, Adafruit NeoPixel) são baixadas sozinhas pelo
`lib_deps`. **Não instale nada à mão.**

### Placas

A padrão é a **LOLIN (WEMOS) D1 mini** (`d1_mini`, flash 4 MB com 1 MB de sistema de arquivos).
Já configuradas como alternativas:

```bash
pio run -e nodemcuv2      # NodeMCU v2/v3 (ESP-12E)
pio run -e d1_mini_pro    # LOLIN D1 mini Pro, 16 MB
```

Na dúvida sobre o modelo: uma D1 mini tem 16 pinos e um ESP-12 no centro; uma NodeMCU é maior,
com 30 pinos. `pio boards esp8266` lista todas as suportadas.

**Consumo compilado:** 33,6 % da flash e 38,8 % da RAM da D1 mini.

### Depois de gravar

1. Energizar. O buzzer dá um bipe de autoteste e o LED pisca em teal.
2. Conectar no Wi-Fi **`COMISSIO-K01`** (senha `comissio2026`).
3. Abrir **`http://192.168.4.1`**.
4. Apertar as botoeiras: cada evento aparece na tela assinado com operador, matrícula e número de
   sequência.

Pinagem e esquema de ligação: [A Botoeira](A-Botoeira) e
[`docs/HARDWARE.md`](https://github.com/MrWlker/comissio/blob/main/docs/HARDWARE.md).

---

## Regerar diagramas e slides

Só é necessário se você mexer neles.

```bash
npm i                              # pptxgenjs + playwright (apenas de build)
npx playwright install chromium    # só na primeira vez

npm run diagramas                  # arquitetura.png, fluxo.png, ihm.png
npm run slides                     # COMISSIO_Grupo6_Desafio6.pptx
```

Os slides usam os PNGs dos diagramas — se mudar um diagrama, rode `diagramas` **antes** de
`slides`.

> **Distribuições antigas:** em Ubuntu 20.04 e similares o Playwright não fornece o Chromium.
> Aponte para um Chrome já instalado:
> ```bash
> PW_CHROMIUM=/opt/google/chrome/chrome npm run diagramas
> ```

---

## No dia da apresentação

A IHM roda sozinha no navegador, **sem hardware nenhum**. O ESP8266 é a demonstração de que o
conceito é implementável — não uma dependência da apresentação. Se ele não subir, `npm start`
resolve.

### Roteiro da demonstração ao vivo

Nesta ordem, com **o som ligado** (sem áudio o TTS não existe):

1. Aprovar uma malha em **um toque** — LED, bipe, registro assinado
2. Enviar uma **mensagem pré-composta** — ouvir a voz sintetizada
3. Ligar o **modo varredura** e confirmar com a barra de espaço
4. **Derrubar a rede** pelo switch e mostrar o buffer + a sinalização âmbar
5. **Gerar a folha de teste** e mostrar o hash de fechamento da cadeia

Roteiro minuto a minuto e checklist completo em `web/defesa.html`.

---

## Estrutura do repositório

```
comissio/
├── web/            ihm.html · defesa.html · index.html
├── firmware/       platformio.ini · src/main.cpp
├── docs/           ENUNCIADO · MEMORIAL · DECISOES · HARDWARE + o .docx do professor
├── wiki/           fonte destas páginas
├── diagramas/      *.html são as fontes; *.png são gerados por render.js
├── slides/         deck.js gera o .pptx
└── serve.js        servidor local sem dependências
```

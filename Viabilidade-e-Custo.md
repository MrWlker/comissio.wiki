# Viabilidade e Custo

> *"Uma solução visualmente interessante, mas tecnicamente inviável, não receberá pontuação
> máxima."* — o enunciado.

---

## Custo

### Botoeira de campo

| Item | R$ |
|---|---:|
| Wemos D1 mini (ESP8266) | 25 |
| 4 botoeiras 22 mm + 1 cogumelo 40 mm preto | 140 |
| Caixa IP54 + prensa-cabos | 60 |
| LED RGB, buzzer, motor de vibração, transistores, diodo, resistores | 25 |
| Jack P2 3,5 mm + cabos | 25 |
| Etiqueta gravada | 8 |
| Powerbank 5 V | 70 |
| **Subtotal** | **≈ 354** |

### Célula completa de comissionamento

| Item | R$ |
|---|---:|
| Botoeira COMISSIO | 354 |
| Tablet Android básico + suporte articulado | 900 |
| Raspberry Pi 4 — broker, gateway de voz, geração da folha | 600 |
| Ponto de acesso + bateria da [maleta itinerante](A-Rede) | 600 |
| Maleta / caixa de transporte | 150 |
| **Total** | **≈ 2.604** |

**Escalonamento:** cada técnico adicional custa apenas botoeira + tablet, ≈ **R$ 1.250**.

> **A comparação que importa:** uma única malha reprovada por erro de transcrição de papel,
> descoberta na partida da planta, custa mais que o sistema inteiro em parada e retrabalho.
>
> O retorno **não depende** de a empresa contratar uma pessoa com deficiência. Ele existe pela
> eliminação do papel.

---

## Plano de verificação

A resposta à pergunta 10 do júri — *"como vocês comprovariam que o sistema realmente
funciona?"*. Ninguém espera que o grupo já tenha os dados; espera que saiba **como obtê-los**.

| Métrica | Como medir | Meta |
|---|---|---|
| Latência ponta a ponta | *timestamp* de envio × recebimento, exibido na própria IHM | **≤ 2 s** |
| Tempo por malha testada | cronômetro, COMISSIO × papel e rádio, mesmo técnico | **≥ 20 % menor** |
| Taxa de erro de registro | auditoria de 50 registros contra o valor real | **0 erro de tag** |
| Mensagens compreendidas na 1ª tentativa | contagem de *"repete aí"* no canal | **≥ 95 %** |
| Falsos acionamentos | log de eventos desfeitos em 24 h | **≤ 1 %** |
| Latência do HOLD | medição direta | **≤ 2 s** |
| Autonomia de bateria | uso contínuo | **≥ 1 turno de 8 h** |
| Integridade do log | alterar um registro no meio da cadeia e recalcular | **100 % detectado** |

## Ensaios de aceitação do dispositivo

| Ensaio | Método | Critério |
|---|---|---|
| Anti-repique | 100 acionamentos rápidos por botão | 0 evento duplicado |
| Confirmação em dois tempos | 20 toques únicos no B2 | 0 reprovação gravada |
| Pressão longa do cogumelo | 20 toques curtos + 20 longos | 0 falso HOLD; 20 HOLD válidos |
| Buffer offline | desligar o AP, gerar 10 eventos, religar | 10 eventos sincronizados, 0 perda |
| Percepção do feedback | acionar com protetor auricular e luva | 100 % percebido (vibração) |
| Corte automático do powerbank | 30 min ocioso | 0 desligamento |
| **Distinção do cogumelo** | mostrar a 5 técnicos e perguntar o que o botão preto faz | **0 resposta "parada de emergência"** |
| Alcance do enlace | afastar-se até perder confirmação | sinalização âmbar em ≤ 3 s; 0 evento dado como entregue |

A estrutura desses ensaios segue a **IEC 62381** (FAT / SAT / SIT), que é a norma de aceitação
de sistemas de automação em indústria de processo.

---

## A maior dificuldade de implantação

Não é a botoeira — essa é montagem de bancada. É o **gateway de áudio com o sistema de rádio da
obra**: integração com equipamento de terceiro, com interface própria, e o item de maior risco
de cronograma.

### Como ele funciona

```
   Raspberry Pi                                    Rádio base
 ┌────────────────────┐                          ┌──────────────────────────┐
 │ TTS                │   divisor resistivo      │                          │
 │   saída de áudio ──┼──[10k]──┬───[1k]──── MIC ┤ entrada de microfone     │
 │                    │        GND ───────── GND ┤ terra comum              │
 │   GPIO "PTT" ──[1k]┼── 4N25 ──── coletor ──── ┤ linha de PTT             │
 │   GPIO "COR" ◄─────┼── 4N25 ◄──────────────── ┤ saída de squelch / COR   │
 └────────────────────┘                          └──────────────────────────┘
```

1. O broker sintetiza o áudio (*"Kássio, malha FIT-2103: forçar 50 %"*).
2. **Verifica a portadora (COR/squelch)**: se o canal está ocupado, espera. Obrigatório — o
   rádio é half-duplex, e transmitir por cima de alguém é pior que não transmitir.
3. Aciona o PTT pelo optoacoplador, aguarda ~300 ms, reproduz o áudio, solta o PTT.
4. O log registra que a locução foi ao ar, com hora.

**Notas de projeto:** o optoacoplador é obrigatório (isola galvanicamente e evita laço de terra,
causa clássica de zumbido e queima de entrada). O nível de saída do Pi é muito maior que o de um
microfone — o divisor atenua para a faixa de mV esperada, ajustado em bancada com o rádio em
modo de teste. E **limitar a locução a ~8 s**: frase longa demais ocupa o canal e irrita a
equipe, o que reintroduziria a barreira B4 por outro caminho.

### Plano B

Se a integração com o rádio da obra não for autorizada, cada destinatário recebe a voz num
pequeno alto-falante ou fone ligado ao próprio tablet. Perde-se o alcance do canal comum,
mantém-se a saída em voz.

---

## Condições de implantação

| Requisito | Situação |
|---|---|
| Cobertura de rede | **Nenhuma dependência da obra** — o sistema traz a própria. Ver [A Rede](A-Rede) |
| Área classificada | Fora do escopo do protótipo; exigiria dispositivo Ex ia certificado |
| Integração com o rádio | O item de maior risco; plano B documentado |
| Calibração das frases | Precisa de uma sessão com a equipe real e com o usuário |
| Login | PIN ou NFC no início do turno, para a autoria não depender de posse do aparelho |

**Próximo:** [Decisões de Projeto](Decisoes-de-Projeto)

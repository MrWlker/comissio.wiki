# Registro e Autoria

Camada 3 do sistema. É aqui que mora o requisito [R3](Requisitos) — **preservar a autoria
técnica** — que é a metade do desafio que a maioria das soluções esquece.

---

## O problema do papel

Hoje o registro é manuscrito numa prancheta e depois digitado por alguém. Isso produz:

- **retrabalho** — a mesma informação escrita duas vezes;
- **erro de transcrição** — descoberto, na pior das hipóteses, na partida da planta;
- **rastreabilidade fraca** — quem assinou o quê, e quando?
- **sem assinatura eletrônica** — nada impede alguém de "ajustar" uma folha depois.

Nada disso é específico do Kássio. É a barreira [B5](Diagnostico-das-Barreiras), e ela atrasa a
obra inteira.

## O que o COMISSIO grava

Cada evento carrega:

```json
{
  "est":  "COMISSIO-K01",
  "op":   "K. ALVES",
  "mat":  "40912",
  "seq":  147,
  "ms":   918442,
  "evt":  "B1_APROVAR",
  "det":  "malha aprovada",
  "prev": "7d03829123f5…",
  "hash": "95e1ded76f5b…"
}
```

**Matrícula + carimbo de tempo em todo evento.** É isso que impede a autoria de migrar: o
registro nasce assinado, no ato, por quem tomou a decisão técnica.

---

## Imutabilidade é mecanismo, não adjetivo

Dizer que o log é "imutável" e parar por aí é marketing. A pergunta previsível de uma banca
técnica é: **"como vocês garantem?"**

### Encadeamento por hash

Cada evento gravado carrega o **SHA-256 do evento anterior**. Os registros formam uma corrente:

```
evento 1  →  hash₁ = SHA-256(dados₁ + "000…0")
evento 2  →  hash₂ = SHA-256(dados₂ + hash₁)
evento 3  →  hash₃ = SHA-256(dados₃ + hash₂)
                                        ↑
              alterar o evento 1 muda hash₁,
              que muda hash₂, que muda hash₃…
```

Alterar ou remover qualquer evento passado **invalida o hash de todos os que vieram depois**, e
a quebra é detectável por qualquer pessoa que recalcule a cadeia. O rodapé da folha de teste
imprime o **hash de fechamento** do dia — é ele que torna o documento auditável.

> **Está implementado no protótipo.** Abra a [IHM](Como-Rodar), veja o hash em cada linha do
> registro, o hash de fechamento no rodapé, e o indicador de integridade da cadeia. A
> verificação roda de verdade: se a cadeia quebrar, a interface escreve **"⚠ CADEIA QUEBRADA"**.

### Número de sequência

A botoeira contribui com um `seq` incremental por evento. Uma **lacuna na numeração** também é
detectável — não basta remover um registro e recalcular a cadeia inteira, porque o número
sumiria.

### Onde o encadeamento fica

No **serviço de registro (camada 3)**, não no ESP8266.

O dispositivo de campo é um **emissor**, nunca a autoridade do log. Confiar a integridade do
documento oficial da obra a uma peça de R$ 25 presa na cintura de alguém seria erro de projeto —
ela pode cair, molhar, ficar sem bateria ou ser trocada.

---

## Nunca presumir entrega

Um risco que uma solução mal feita **criaria**: ele acreditar que comunicou algo que não chegou.

Por isso, sem confirmação de rede:

- **LED âmbar** aceso;
- **vibração dupla** — percebida a 95 dB, sob luva e protetor auricular;
- **estado explícito na tela**, com contador de eventos em buffer;
- o evento vai para **buffer local** em LittleFS e sincroniza na reconexão.

E toda mensagem crítica exige ***acknowledge*** do destinatário, exibido na tela de quem enviou.

> **Falha silenciosa é pior que falha visível.** Ver [Decisões de Projeto](Decisoes-de-Projeto) · D7.

---

## O produto: a folha de teste de malha

O log gera o ***loop test sheet*** em PDF, com tag, serviço, sinal, valor registrado, resultado,
hora e matrícula — assinado por ele, com o hash de fechamento no rodapé.

**Este é o documento oficial da obra**, não um relatório paralelo. Essa distinção é o requisito
[R10](Requisitos) em ação: se o sistema gerasse um documento à parte, ele seria "a coisa do
Kássio" e morreria no primeiro dia de pressão de cronograma.

A estrutura da folha segue a **IEC 62381** (FAT / SAT / SIT), e a nomenclatura das malhas segue
a **ANSI/ISA-5.1**.

---

## Quem mais ganha

Rastreabilidade e evidência auditável de comissionamento interessam ao cliente, à qualidade e ao
*as-built*. O fim da digitação posterior elimina retrabalho para a equipe inteira. Um log
assinado com carimbo de tempo é exatamente o que uma auditoria de obra pede.

→ [Benefícios para Outros](Beneficios-para-Outros)

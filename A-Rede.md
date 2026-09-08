# A Rede

**A rede é nossa, não da obra.** Esta é a decisão de arquitetura que sustenta a viabilidade do
projeto inteiro, e é a resposta à objeção técnica mais provável do júri.

---

## O erro que quase cometemos

A primeira versão do projeto dizia que a cobertura Wi-Fi era *"item de infraestrutura da obra, e
uma planta automatizada moderna normalmente já a tem"*.

Isso é **factualmente errado no nosso cenário**:

> **Comissionamento acontece antes da planta operar.** A rede Wi-Fi industrial é, ela própria,
> um item a ser comissionado. Ela tipicamente ainda não existe — ou existe pela metade —
> exatamente quando precisaríamos dela.

Projetar em cima dela seria projetar sobre uma infraestrutura que só fica pronta depois de nós.

## A observação que destrava o problema

> **Comissionamento é localizado.** Nunca se testa a planta inteira de uma vez. Testa-se uma
> malha por vez, e as pessoas envolvidas naquele teste são três: quem está no instrumento, quem
> está no painel ou na sala de racks, e quem está na sala de controle.

Portanto o sistema **não precisa de cobertura de planta** — precisa de cobertura **da área sob
teste**. Isso transforma *"precisamos de Wi-Fi em toda a instalação"* (inviável, e fora do nosso
controle) em *"precisamos de um ponto de acesso que anda com a equipe"* (R$ 600).

---

## A maleta de comissionamento

Raspberry Pi (broker MQTT, gateway de voz e geração da folha) + ponto de acesso próprio +
bateria, numa maleta apoiada na área que está sendo testada. Ela se desloca com a frente de
trabalho.

## Degradação em quatro camadas

| Camada | Enlace | Quando vale |
|:---:|---|---|
| **1** | Wi-Fi industrial da obra | **se** existir — é bônus, nunca requisito |
| **2** | Ponto de acesso da maleta COMISSIO | o modo normal de operação |
| **3** | Ponto de acesso do próprio ESP8266, sempre ligado (`WIFI_AP_STA`) | a botoeira **é** a rede; o tablet conecta direto nela |
| **4** | Buffer local em LittleFS + sinalização âmbar | nada se perde e **nada se presume entregue** |

Nenhuma delas é obrigatória. O firmware mantém a camada 3 ligada o tempo todo, por projeto.

---

## Os limites que assumimos

Assumir isto antes de ser perguntado vale ponto no critério de argumentação:

- **2,4 GHz.** O ESP8266 opera apenas nessa faixa — a mais congestionada, e a que pior atravessa
  estrutura metálica, tanque e pipe rack.
- ***Roaming* lento.** A troca entre pontos de acesso no ESP8266 leva segundos (reassociação,
  endereçamento e reconexão MQTT), o que degrada a meta de 2 s justamente enquanto o usuário se
  desloca. As camadas 2 e 3 existem por causa disso: quanto mais perto o enlace, menos ele
  depende de infraestrutura e de *roaming*.
- **Alcance.** Fora de alcance de todas as camadas, a mensagem não sai — **exatamente como um
  rádio fora de alcance**. A diferença é que o COMISSIO **avisa**, e o rádio não.

## Segurança de rede

A rede do COMISSIO é **segregada, sem rota para a rede de controle** (DCS/CLP). Não existe
caminho lógico entre o dispositivo de campo e o sistema que opera a planta.

É assim que o requisito [R11](Requisitos) deixa de ser promessa de intenção e vira propriedade
verificável da arquitetura, no sentido de **zonas e condutos** da ABNT NBR IEC 62443.

## Evolução prevista

Para áreas muito extensas: um enlace **sub-GHz (LoRa, 915 MHz)** redundante apenas para os
eventos críticos — HOLD, aprovação, reprovação e token. São cargas de cerca de 100 bytes; a
faixa sub-GHz atravessa estrutura industrial muito melhor que 2,4 GHz e alcança quilômetros, a
cerca de R$ 40 por nó. O Wi-Fi continuaria carregando a interface rica do tablet.

**Não faz parte do protótipo** — é a resposta de engenharia para *"e se a área for grande?"*.

---

> **Na defesa, nunca diga "uma planta moderna já tem Wi-Fi".** No comissionamento ela não tem. A
> resposta certa é a inversão: comissionamento é localizado, então a rede anda com a equipe.

Ver também: [Decisões de Projeto](Decisoes-de-Projeto) · D11

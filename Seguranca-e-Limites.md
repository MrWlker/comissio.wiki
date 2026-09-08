# Segurança e Limites

> Declarar o limite de escopo **antes** de o júri perguntar é o que separa um projeto "aprovado"
> de um "aprovado com ressalvas".

---

## O que este sistema NÃO é

O COMISSIO é um sistema **administrativo, de comunicação e registro**. Ele **não** é função
instrumentada de segurança:

- ❌ não aciona, não intertrava e não para nenhum equipamento da planta;
- ❌ não substitui a botoeira de emergência física, que continua sendo a de sempre;
- ❌ não tem classificação SIL e não está sob a **ABNT NBR IEC 61508** nem a
  **ABNT NBR IEC 61511**;
- ❌ não é intrinsecamente seguro: não entra em área classificada (Ex);
- ❌ o botão **B5 é um *hold de teste*** — um comando administrativo à equipe (*"parem o
  teste"*), **não** um *trip* de processo.

> Essa separação é **deliberada**, não uma limitação envergonhada: acessibilidade **não pode**
> ser obtida às custas de segurança funcional, e um ESP8266 não é hardware de segurança.

Prometer função de segurança sem as normas correspondentes é o caminho mais rápido para
*"reprovado tecnicamente"*.

---

## O risco que criamos e corrigimos

Vale contar isso na defesa, porque mostra processo de engenharia em vez de sorte.

A primeira versão especificava um **cogumelo vermelho** de 40 mm. Parecia natural — cogumelo
grande, vermelho, prioridade máxima.

Está errado. A **ABNT NBR IEC 60073** reserva o vermelho para emergência, e a
**ABNT NBR ISO 13850** define a parada de emergência como atuador **vermelho sobre fundo
amarelo**, tipo cogumelo. Um cogumelo vermelho num dispositivo que **não para nada** faz alguém:

- apertar esperando um *trip* que não vem; ou
- deixar de procurar a botoeira de emergência verdadeira porque tem uma vermelha mais perto.

Seria uma **condição de risco criada por nós** — exatamente o que a pergunta 3 do júri procura.

**Correção:** atuador **preto**, gravado `HOLD DE TESTE — NÃO É PARADA DE EMERGÊNCIA`,
sinalização **âmbar**. Custo: zero.

---

## Análise de falhas

| Falha | Efeito | Mitigação |
|---|---|---|
| **Perda de enlace de rede** | Mensagem não chega | Degradação em [quatro camadas](A-Rede); LED âmbar + vibração dupla; eventos em buffer local (LittleFS) sincronizados na reconexão. **A ausência de confirmação é sinalizada** — nunca se presume entrega |
| **Bateria acabando** | Perda do dispositivo | Aviso em 20 % e 10 %; autonomia dimensionada para um turno; powerbank trocável a quente |
| **Botão travado ou repique** | Registro falso | Debounce por software (50 ms), confirmação em dois tempos, desfazer em 10 s |
| **Broker fora do ar** | Sistema parado | O próprio ESP responde em modo AP e os tablets continuam recebendo. Contingência documentada: volta-se ao rádio e ao papel, com digitalização depois |
| **Mensagem entendida errado** | Erro de teste | Frases pré-compostas eliminam ambiguidade; mensagem crítica exige *acknowledge* visível ao emissor |
| **Uso do crachá alheio** | Perda de autoria | Login por PIN ou NFC no início do turno; log `append-only` [encadeado por hash](Registro-e-Autoria) — adulteração detectável |

> **E o mais importante:** nenhuma falha do COMISSIO tem consequência de segurança, porque ele
> **não tem autoridade nenhuma sobre a planta**. A falha é degradante em camadas, não
> catastrófica.

---

## Riscos novos que a solução poderia criar

A pergunta 3 do júri — *"sua solução cria alguma nova condição de risco?"* — merece uma resposta
honesta com três itens, não uma negativa:

### 1. Falsa sensação de entrega
Se ele acreditasse ter comunicado algo que não chegou, teríamos criado um risco novo.
**Mitigação:** mensagem crítica exige *acknowledge*; o estado offline é sinalizado em três
canais; nada é dado como entregue sem confirmação.

### 2. Acionamento acidental
Reprovar uma malha por engano gera retrabalho para toda a equipe.
**Mitigação:** confirmação em dois tempos, debounce, desfazer de 10 s.

### 3. Distração com tela em área industrial
**Mitigação:** é exatamente por isso que a botoeira existe **além** do tablet — as ações
críticas se fazem sem olhar para nada.

### 4. Confusão com a parada de emergência
Criado por nós na primeira versão, corrigido: ver acima.

E o risco que deliberadamente **não** criamos: nenhuma interface do sistema com o processo.

---

## Segregação de rede

A rede do COMISSIO é **segregada, sem rota para a rede de controle** (DCS/CLP). Não existe
caminho lógico entre o dispositivo de campo e o sistema que opera a planta.

Isso faz o requisito [R11](Requisitos) deixar de ser promessa e virar **propriedade verificável
da arquitetura**, no sentido de zonas e condutos da ABNT NBR IEC 62443. É uma coisa dizer "não
vamos mexer no DCS"; é outra dizer "não há rota para o DCS".

---

## Limitações honestas

- **Área classificada (Ex):** o protótipo não é intrinsecamente seguro. Em zona 0/1/2 seria
  necessário um dispositivo certificado Ex ia — existe no mercado, mas muda o custo.
- **Alcance de rádio:** fora do alcance de todas as camadas de enlace, a mensagem não sai. O
  sistema sinaliza, não presume entrega — mas não teleporta o dado.
- **2,4 GHz e *roaming*:** o ESP8266 só opera em 2,4 GHz e troca de AP lentamente. As camadas de
  rede própria existem por causa disso.
- **Gateway de áudio:** o TTS precisa de uma interface com o sistema de rádio da obra. É o ponto
  de integração mais trabalhoso do projeto. Plano B documentado em
  [Viabilidade](Viabilidade-e-Custo).
- **Frases pré-compostas** precisam ser calibradas com a equipe real; a lista inicial cobre o
  comissionamento típico de instrumentação, não todo tipo de planta.
- **Modo varredura** é mais lento que apontar; é alternativa, não o modo padrão.
- **Leitor de tela:** a IHM não foi testada com leitor de tela. Para baixa visão, o atendimento
  é parcial.
- **Sem validação com o usuário:** o projeto partiu do enunciado e da conversa em aula.

**Próximo:** [Viabilidade e Custo](Viabilidade-e-Custo)

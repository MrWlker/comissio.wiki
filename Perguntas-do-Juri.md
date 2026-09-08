# Perguntas do Júri

As dez perguntas estão **no próprio enunciado** — o júri não vai inventar nada. Estas são as
respostas preparadas.

> Durante a defesa, **qualquer integrante pode ser questionado**. O professor e o júri podem
> dirigir perguntas a membros específicos para verificar domínio individual. Todos precisam do
> projeto inteiro, não só da própria parte.

---

### 1 · Como Kássio utilizaria esse equipamento durante uma emergência?

Numa emergência **de teste** — algo saiu errado durante o *loop test* — ele pressiona o cogumelo
B5 por 800 ms. Em menos de 2 s, toda a equipe recebe o HOLD em texto e em voz no rádio, com a
tag da malha e a identificação dele. Confirmação por vibração, que ele sente sem olhar.

**O argumento forte:** ele fica **mais rápido que um colega falando no rádio**. Um botão
cogumelo chega antes de qualquer frase, para qualquer pessoa.

Numa emergência **de processo**, a botoeira de emergência física da planta continua sendo a de
sempre, e ele a alcança como qualquer outro operador. O COMISSIO não substitui, não duplica e
não interfere nela — e é por isso que o cogumelo dele é preto.

### 2 · O que acontece se esse sistema falhar?

A falha é **degradante em camadas**, não catastrófica.

O enlace degrada em quatro camadas: Wi-Fi da obra se existir → AP da maleta COMISSIO → AP do
próprio ESP8266 → buffer local com sinalização. Se o broker cair, o ESP responde em modo AP e os
tablets continuam recebendo. Se todos os enlaces caírem, os eventos vão para buffer e o LED
âmbar mais a vibração dupla avisam **ele** de que não houve confirmação. Se o dispositivo morrer,
a contingência é documentada: volta-se ao rádio e ao papel, com digitalização depois.

**E o mais importante:** nenhuma falha do COMISSIO tem consequência de segurança, porque ele não
tem autoridade nenhuma sobre a planta.

### 3 · Sua solução cria alguma nova condição de risco?

Sim — quatro, e todas mitigadas por projeto.

**Falsa sensação de entrega.** Mensagem crítica exige *acknowledge*; o estado offline é
sinalizado em três canais. Nunca se presume entrega.

**Acionamento acidental.** Confirmação em dois tempos, debounce de 50 ms, desfazer de 10 s.

**Distração com tela em área industrial.** É por isso que a botoeira existe além do tablet: as
ações críticas se fazem sem olhar para nada.

**Confusão com a parada de emergência.** Este nós criamos na primeira versão e corrigimos: o
cogumelo era vermelho. Hoje é preto, gravado *"não é parada de emergência"*, com sinalização
âmbar — porque a ABNT NBR IEC 60073 reserva o vermelho para emergência.

E o risco que deliberadamente **não** criamos: nenhuma interface do sistema com o processo.

### 4 · Essa adaptação depende permanentemente de outra pessoa?

**Não.** Ele seleciona a malha, pede a simulação, lê o instrumento, **decide**, registra e
assina. Nenhuma dessas etapas passa por terceiro.

A única "dependência" que resta é a que qualquer comissionamento tem: alguém na sala de controle
força o sinal enquanto alguém no campo confere. Isso é **divisão de trabalho entre dois
técnicos**, não assistência a uma pessoa — e existiria igual com qualquer profissional naquele
posto.

### 5 · Qual princípio do Desenho Universal é mais importante neste projeto?

**Uso Equitativo**, o primeiro. Porque é ele que decide se o que fizemos é uma adaptação
individual ou Desenho Universal.

Se tivéssemos escolhido "baixo esforço físico" como norte, teríamos construído um aparelho *do*
Kássio. Escolhendo uso equitativo, o dispositivo é da equipe, usa componente de almoxarifado e
gera o documento oficial da obra — e por isso continua fazendo sentido mesmo sem ele.

### 6 · Existe alguma solução mais simples?

Consideramos três e descartamos por motivo técnico:

**Só um app de mensagens no celular.** Mais simples, mas exige teclado e motricidade fina — a
barreira B2 continua — e não chega em quem está de rádio na mão.

**Um acompanhante que fala e anota por ele.** Resolve a comunicação e destrói a autonomia. É
exatamente o que o enunciado proíbe.

**Reconhecimento de voz (ASR).** Parece a solução óbvia e é a pior aqui: modelos são treinados em
fala típica e degradam justamente com disartria. Seria tecnologia sofisticada resolvendo o
problema errado.

O que **mantivemos** simples: cinco botões e frases fechadas. A parte "cara" é software rodando
num Raspberry Pi.

### 7 · Quanto dessa solução poderia ser aplicada aos demais trabalhadores?

**Praticamente tudo.** O registro digital assinado, as frases pré-compostas, o log rastreável, o
botão de HOLD e a leitura remota servem à equipe inteira sem nenhuma modificação — e resolvem
problemas que ela já tem hoje.

Específico do Kássio sobram **duas coisas**: o modo varredura e o jack P2 para acionador
adaptativo. Custam **seis reais e uma função no firmware**. Essa proporção é a melhor resposta ao
que o trabalho pergunta.

### 8 · A proposta poderia atender outra pessoa com características diferentes?

Sim, em boa parte.

**Pessoa surda ou com perda auditiva:** tudo que o sistema comunica é redundante em visual e
tátil; ela ganha até mais que o Kássio, porque passa a receber por texto o que hoje só existe no
rádio.

**Lesão temporária, braço imobilizado, luva pesada:** o jack P2 e os alvos grandes já atendem.

**Quem não domina o idioma:** as frases fechadas eliminam ambiguidade e sotaque.

**Baixa visão:** atende parcialmente — LED, voz e alvos grandes ajudam, mas a IHM precisaria de
compatibilidade com leitor de tela, que não implementamos. **É uma limitação que assumimos.**

### 9 · Qual seria a maior dificuldade de implantação?

O **gateway de áudio com o sistema de rádio da obra**. É integração com equipamento de terceiro,
com interface própria, e é o item de maior risco de cronograma — bem mais que a botoeira, que é
montagem de bancada. O esquema está detalhado em [Viabilidade](Viabilidade-e-Custo).

**Plano B:** se a integração não for viável, cada destinatário recebe a voz num alto-falante
ligado ao próprio tablet. Perde-se o alcance do canal comum, mantém-se a saída em voz.

A segunda dificuldade **não** é a cobertura Wi-Fi da planta — durante o comissionamento ela ainda
não existe, e é por isso que o COMISSIO traz a própria rede. Ver [A Rede](A-Rede).

### 10 · Como vocês comprovariam que o sistema realmente funciona?

Com **métricas, cada uma com meta e método** — não com opinião. Latência ≤ 2 s por *timestamp*.
Tempo por malha ≥ 20 % menor que papel e rádio. Zero erro de tag numa auditoria de 50 registros.
≥ 95 % de mensagens compreendidas na primeira tentativa, contando os *"repete aí"* no canal.
≤ 1 % de falsos acionamentos. Integridade do log 100 % detectada ao adulterar um registro.

Mais os ensaios de aceitação do dispositivo. Tabela completa em
[Viabilidade e Custo](Viabilidade-e-Custo).

---

## Outras perguntas prováveis

### Por que ESP8266 e não um CLP?

Porque o dispositivo **não tem função de segurança nem atua no processo** — não há requisito que
exija um CLP. Um ESP8266 entrega Wi-Fi, servidor web e MQTT por R$ 25, o que torna o protótipo
demonstrável. Numa implantação real, o que mudaria não seria o processador e sim a
**certificação**: dispositivo Ex ia se houver área classificada, e invólucro industrial
homologado.

### Isso não infantiliza o Kássio, dando a ele um aparelho especial?

Ao contrário — o requisito R10 existe exatamente para impedir isso. O dispositivo é da equipe
inteira, usa botoeira de almoxarifado, e o documento que gera é o oficial da obra. Se houvesse um
"modo Kássio", o projeto teria falhado no princípio 1.

### Ele não poderia simplesmente digitar a mensagem?

Digitar é justamente a barreira B2: alvos pequenos, movimento repetitivo e preciso, em pé, sem
apoio. O campo de texto livre **existe** na IHM — mas é opcional, nunca obrigatório. Nenhuma
tarefa de campo pode exigir teclado.

### Vocês testaram com o Kássio?

**Não — e essa é uma limitação real do trabalho, que assumimos.** Partimos das informações da
conversa em aula e do enunciado, e projetamos de modo que as escolhas possam ser **verificadas**:
por isso todo requisito tem critério mensurável e existe um plano de ensaios. A primeira coisa
numa implantação real seria calibrar as frases pré-compostas com ele e com a equipe.

### E o custo — vale a pena?

A célula completa sai por ≈ R$ 2.600, e cada técnico adicional por R$ 1.250. Para comparar: uma
única malha reprovada por erro de transcrição de papel, descoberta só na partida da planta, custa
mais do que o sistema inteiro em parada e retrabalho. **O retorno não depende de contratar uma
pessoa com deficiência** — ele existe pela eliminação do papel.

---

## Três armadilhas na apresentação

1. **Não comece pela solução.** A rubrica avalia diagnóstico antes de proposta — quem abre
   mostrando a botoeira perde ponto no critério 1.
2. **Nunca diga "aí alguém ajuda ele".** Qualquer transferência de atividade reduz o critério de
   autonomia. Se citar apoio, cite como divisão de trabalho que existiria com qualquer técnico.
3. **Não venda o sistema como equipamento de segurança.** É o caminho mais rápido para
   "reprovado tecnicamente". Diga o limite de escopo **antes** de ser perguntado.

E uma quarta: **nunca diga que "uma planta moderna já tem Wi-Fi"**. No comissionamento ela não
tem.

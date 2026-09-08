# 5 · Validação pelo Desenho Universal

> Etapa 5. O enunciado não exige que a solução use os sete princípios igualmente — exige
> **demonstrar que todos foram analisados**, e mostrar *onde* aparecem no projeto.
>
> *"Não basta apresentar os princípios teoricamente."*

---

## A matriz

| Princípio | Como aparece no projeto | Atendido? |
|---|---|:---:|
| **1 · Uso Equitativo** | A botoeira usa componentes industriais padrão de 22 mm — o mesmo dispositivo é entregue a toda a equipe, não só a ele. O documento gerado é o *loop test sheet* oficial da obra, não um relatório paralelo. A mensagem sai como voz no rádio que a equipe já usa, então ninguém troca de ferramenta para falar com ele. **Não existe "modo Kássio".** | **Sim** |
| **2 · Uso Flexível** | Três formas de entrada (botoeira, toque na tela, acionador adaptativo pelo jack P2) e duas de saída (texto na tela + voz no rádio). Modo varredura para quem usa um único acionador. Operável sentado, em pé ou em cadeira de rodas. | **Sim** |
| **3 · Uso Simples e Intuitivo** | Código de cores da indústria conforme a ABNT NBR IEC 60073 (verde aprova, vermelho reprova, âmbar sinaliza condição anormal). Mensagens em dois níveis, sem sintaxe a decorar, sem treinamento prévio. Um sistema tecnicamente complexo com **interface de cinco botões**. | **Sim** |
| **4 · Informação Perceptível** | Toda confirmação é redundante em quatro canais: LED, buzzer, vibração e texto. A vibração garante percepção a 95 dB e sob protetor auricular; o LED garante percepção sem áudio. | **Sim** |
| **5 · Tolerância ao Erro** | Debounce de 50 ms; confirmação em dois tempos para reprovar e para o HOLD; desfazer disponível por 10 s; o registro só é gravado após confirmação explícita; buffer local se a rede cair. O cogumelo é **preto**, jamais vermelho sobre amarelo, para não ser confundido com a parada de emergência. **O sistema não tem autoridade sobre nenhum intertravamento da planta** — não pode causar manobra indevida. | **Sim** |
| **6 · Baixo Esforço Físico** | Um acionamento por registro, força < 3 N, nenhuma escrita manual, nenhum PTT sustentado. Elimina a tarefa mais custosa do dia — escrever em pé na prancheta — **para qualquer técnico**. | **Sim** |
| **7 · Tamanho e Espaço** | Botoeira e tablet em suporte articulado dentro da faixa de alcance de 0,80 m a 1,20 m (ABNT NBR 9050). Valores de instrumentos elevados chegam pela rede, sem exigir subida em plataforma. | **Parcialmente** |

---

## Sobre o "Parcialmente"

O princípio 7 é o único que o projeto **não** atende integralmente, e dizer isso é deliberado.

O COMISSIO resolve o alcance dos comandos e a leitura remota de instrumentos elevados. Mas ele
**não elimina toda barreira arquitetônica da planta** — escadas, plataformas, corredores
estreitos e desníveis são obra civil, fora do escopo de um sistema de comunicação e registro.

Assumir isso vale mais que forçar um "Sim". O critério de argumentação do enunciado pede
explicitamente que os integrantes *"reconheçam eventuais limitações da proposta"*, e uma matriz
com sete "Sim" perfeitos é menos crível que uma com seis e uma ressalva honesta.

---

## Qual princípio é o mais importante aqui

Se o júri perguntar (é a pergunta 5 da lista), a resposta é **Uso Equitativo**, o primeiro.

Porque é ele que decide se o que fizemos é uma adaptação individual ou Desenho Universal.

> Se tivéssemos escolhido *"baixo esforço físico"* como norte, teríamos construído um aparelho
> **do** Kássio — provavelmente muito bom, e que sairia da empresa junto com ele. Escolhendo uso
> equitativo, o dispositivo é da equipe, usa componente de almoxarifado e gera o documento
> oficial da obra. E por isso continua fazendo sentido mesmo sem ele.

Esse raciocínio é o mesmo que responde à
[pergunta obrigatória do enunciado](Beneficios-para-Outros).

---

## Como cada princípio virou decisão de projeto

Não é só análise a posteriori — os princípios dirigiram escolhas concretas:

| Princípio | Decisão que ele forçou |
|---|---|
| 1 · Equitativo | Botoeira de almoxarifado em vez de peça impressa em 3D · TTS no rádio da obra em vez de app próprio |
| 2 · Flexível | Jack P2 + modo varredura, ~R$ 6 |
| 3 · Simples | Vocabulário fechado em dois níveis, sem teclado obrigatório |
| 4 · Perceptível | Três canais físicos de confirmação, não um |
| 5 · Tolerância | Dois tempos no B2, 800 ms no B5, desfazer de 10 s — e o **cogumelo preto** |
| 6 · Esforço | Um acionamento por registro; fim da escrita manual |
| 7 · Espaço | Faixa 0,80–1,20 m; leitura remota de instrumento elevado |

**Próximo:** [Segurança e Limites](Seguranca-e-Limites)

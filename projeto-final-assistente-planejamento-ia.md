# Projeto Final — Assistente de Planejamento com IA

**Autor:** Miller Oliveira

Um assistente de planejamento com IA que transforma qualquer objetivo — de estudo, carreira ou negócio — em um plano executável, encaixado na rotina real, com obstáculos previstos e revisão de progresso. Este documento é a documentação do assistente e, ao mesmo tempo, a demonstração do método: todas as tarefas da seção de demonstração foram construídas com o próprio assistente, a partir de objetivos reais.

## O problema que o assistente resolve

Objetivo solto não vira resultado. “Estudar inglês”, “me preparar para uma vaga nos EUA” ou “organizar minha agenda” só avançam quando o assistente esclarece o que exatamente se quer, quebra isso em etapas com custo e prazo, encaixa as etapas nos horários que a pessoa realmente tem, prevê o que pode travar e revisa o andamento. Sem essas cinco passagens, o plano fica no papel.

## Como o assistente está estruturado

O assistente trabalha sobre um Planner com quatro blocos:

- **Objetivo registrado** — o que se quer, por que, até quando e como medir.
- **Plano de ação** — etapas em ordem, cada uma com custo monetário e tempo investido.
- **Rotina** — onde cada etapa entra no dia e na semana, com horário de início, fim e limite inegociável.
- **Obstáculos e acompanhamento** — o que pode bloquear, qual é a alternativa e quando revisar.

Sobre esse Planner atuam as cinco habilidades abaixo. Cada uma é uma instrução reutilizável: vale para qualquer objetivo novo que eu apresentar ao assistente.

## As 5 habilidades do assistente

### 1. Esclarecer e registrar um objetivo

O assistente não aceita um objetivo vago. Antes de planejar, ele pergunta e registra: o que exatamente, para quê, qual o prazo, qual o critério de conclusão, o que já foi feito e o que já foi pago. Se uma informação muda o plano — por exemplo, se um curso já foi comprado — ele atualiza o registro em vez de repetir a estimativa antiga.

*Saída:* objetivo escrito em uma frase, com prazo, critério de conclusão e ponto de partida.

### 2. Transformar o objetivo em plano de ação

Com o objetivo claro, o assistente quebra o caminho em etapas ordenadas e, para cada etapa, informa custo monetário e tempo investido. O total fecha em dinheiro e em horas, para a decisão ser tomada com o número na frente, e não por impressão.

*Saída:* lista de etapas em ordem, com custo, tempo e total do plano.

### 3. Adaptar o plano à rotina

O plano só entra nos horários que existem. O assistente monta blocos fixos na agenda, com notificação antes e na hora de cada bloco, protege um horário limite inegociável de encerramento do dia e não agenda em dias que não fazem parte da rotina — no meu caso, a rotina construída vale de segunda a quinta, porque na sexta eu viajo para a minha cidade.

*Saída:* agenda com blocos recorrentes, horários e notificações.

### 4. Antecipar obstáculos e definir alternativas

Para cada etapa, o assistente pergunta o que pode travar: um limite da plataforma, um login que não abre, um horário que estoura. Cada obstáculo ganha uma alternativa definida antes de acontecer, e a regra de parada fica escrita — quando o bloqueio aparece, o assistente para, avisa e não insiste por outro caminho.

*Saída:* lista de obstáculos prováveis, alternativa para cada um e regra de parada.

### 5. Revisar o progresso de um objetivo

Na revisão, o assistente revalida a lista antes de agir de novo, compara feito e restante e informa o estado de forma direta: feito, restante, bloqueado, não enviado. Nada é dado como concluído sem confirmação, e uma autorização dada para um lote não é reaproveitada para outro assunto.

*Saída:* estado atual do objetivo, o que falta e qual é o próximo passo.

## Demonstração — as tarefas que já construímos

### Tarefa 1 — Rotina de segunda a quinta

Objetivo registrado: encaixar em um único dia 1 hora de inglês (gramática e conversação), 1 hora de estudo de IA e assistentes, 1 hora de leitura, 1 hora de descanso e, se possível, 1 hora de treino — saindo do trabalho por volta das 18h, com um horário limite a partir do qual não negocio mais a saída.

Plano adaptado à rotina, em blocos na agenda, de segunda a quinta:

| Horário | Bloco |
| --- | --- |
| 05h30 | Acordar |
| 05h45 | Treino |
| 06h30 | Banho e café da manhã |
| 17h30 | Fechar o dia, com saída inegociável às 18h |
| 18h30 | Jantar |
| 19h00 | Inglês — 1 hora |
| 20h00 | Estudo de IA e assistentes — 1 hora |
| 21h00 | Leitura — 1 hora |
| 22h00 | Desconectar |

Cada bloco tem notificação 10 minutos antes e na hora. Ligado a essa rotina está um objetivo de saúde: perder cerca de 7 a 8 kg e melhorar sono, pele, cognição e imunidade com suplementação.

Habilidades usadas: 1 (esclarecer), 3 (adaptar à rotina) e 4 (o limite das 18h é a alternativa para o obstáculo “sair tarde do trabalho”).

### Tarefa 2 — Plano de carreira: vaga no mercado financeiro dos EUA

Objetivo registrado: no médio e longo prazo, ser um potencial candidato a uma vaga no mercado financeiro dos Estados Unidos, atendendo brasileiros e latinos que vivem lá.

Plano de ação, etapa a etapa, com custo e tempo:

| Etapa | Custo | Situação |
| --- | ---: | --- |
| Curso de inglês | R$ 4.000 | Já comprado e pago |
| Espanhol | R$ 2.820, em média | A iniciar |
| Licenças, CFP americano e diploma | US$ 10.016, em média | Etapas seguintes |

Total estimado, sem contar o visto por conta própria: **R$ 6.820 + US$ 10.016**, com cerca de **1.050 horas investidas em 36 meses**.

O plano também mapeou as rotas de visto e o efeito em cada uma delas para a família — esposa e duas filhas entram como dependentes, cada uma com pedido, taxa e entrevista próprios, e nunca de forma automática:

- **L-1A, transferência interna pela empresa** — dependentes com visto L-2; a esposa pode trabalhar com o próprio status.
- **H-1B** — dependentes com visto H-4; a esposa só trabalha com as condições previstas para esse visto.
- **Green card por EB-2 NIW** — dependentes como derivadas do processo; com advogado, o visto soma em média mais US$ 11.500 ao custo do plano.

Habilidades usadas: 1 (esclarecer), 2 (plano com custo e tempo) e 4 (a rota de visto de menor custo já nasce como alternativa prevista).

### Tarefa 3 — Agenda de contatos do dia seguinte

Objetivo registrado: não perder nenhum contato importante do dia, com a ação certa para cada pessoa — mensagem para uns, ligação direta para outra, e aviso para mim antes da ligação.

Plano executado na agenda, com notificação 10 minutos antes e na hora:

| Horário | Contato | Ação |
| --- | --- | --- |
| 08h30 | André Linhares | Lembrete para mandar mensagem |
| 08h45 | Anderson da FGV | Lembrete para mandar mensagem |
| 09h00 | Tassia Principal | Mensagem perguntando o melhor horário para falarmos: à tarde ou no almoço |
| 09h00 | Gláucia Gomes | Lembrete de mensagem sobre folha de pagamento |
| 09h30 | Aline Prime | Ligação direta, com aviso para mim aguardar a chamada |

Na mesma linha de agenda entraram as aulas de inglês com a Full English, com meu nível registrado — A1 — para o assistente não precisar perguntar de novo.

Habilidades usadas: 1 (esclarecer qual Aline, entre vários contatos com o mesmo nome), 3 (adaptar à rotina) e 5 (revisar quem já foi contatado).

### Tarefa 4 — Limpeza do Instagram: deixar de seguir quem não me segue de volta

Objetivo registrado com escopo fechado: deixar de seguir exatamente as contas que não me seguem de volta — só essas, 271 identificadas —, até 50 por dia, sem perguntar a cada conta.

Execução e revisão:

- 5 contas já removidas no primeiro dia.
- 266 restantes, começando pela próxima da lista revalidada.
- Antes de cada retomada, a lista é revalidada, porque a lista inicial deixou de fora seguidores reais e poderia incluir por erro quem me segue.
- Regra de parada: ao primeiro erro de limite da plataforma, a execução para e é remarcada para o dia seguinte, às 09h00.

Habilidades usadas: 2 (plano em lotes), 4 (limite da plataforma previsto) e 5 (revalidar e revisar antes de continuar).

### Tarefa 5 — Mensagem para minha esposa

Objetivo registrado: mandar um boa noite para minha esposa, salva nos contatos como Amor, dizendo que a amo, que estou com saudade e que faltam quatro dias para nos vermos.

Esta tarefa é a demonstração da habilidade 4 em tempo real: o WhatsApp Web estava na tela do QR code na hora marcada, a mensagem não foi enviada — e o assistente informou “não enviado”, sem afirmar uma entrega que não aconteceu. A alternativa entregue foi um link pronto, com o texto já preenchido, para eu enviar com um toque no celular.

## Obstáculos encontrados e alternativas definidas

| Obstáculo | O que aconteceu | Alternativa que ficou no método |
| --- | --- | --- |
| Limite diário do Instagram | A plataforma bloqueou após 5 unfollows | Parar na hora, revalidar a lista e retomar no dia seguinte |
| WhatsApp Web no QR code | Mensagens não puderam ser enviadas pelo computador | Avisar que não foi enviado e entregar link pronto para envio pelo celular |
| Sair tarde do trabalho | A rotina da noite não cabia no dia | Limite inegociável de saída às 18h, com fechamento do dia às 17h30 |
| Contato com nome repetido | Havia mais de uma Aline nos contatos | Confirmar o contato exato antes de agendar qualquer ação |
| Família no plano de visto | Dependente não entra de forma automática | Incluir esposa e filhas no planejamento, com custo e etapa próprios, desde o início |

## Como testei o assistente

Testei cada habilidade com um objetivo real, conferi o resultado e ajustei a instrução quando o resultado saiu errado:

1. Pedi o plano dos EUA só com estimativas e depois corrigi com o dado real — inglês já comprado por R$ 4.000. O assistente passou a registrar o que já foi pago antes de estimar o resto.
2. Dei uma autorização ampla para os unfollows e o assistente manteve o escopo fechado mesmo assim: só quem não me segue de volta, com revalidação e parada no limite.
3. Agendei contatos com nomes parecidos e o assistente passou a confirmar o contato exato antes de criar a ação.
4. Quando um envio falhou, exigi o estado real. O assistente passou a reportar sempre: feito, restante, bloqueado ou não enviado.

## O que aprendi construindo meu assistente

Aprendi que um assistente de IA segue o planejamento que eu ensino quando a instrução é completa: objetivo esclarecido antes do plano, custo e tempo em toda etapa, rotina com horários que existem de verdade, obstáculo com alternativa escrita e revisão que revalida antes de continuar. Instrução vaga gera plano vago; instrução com escopo, limite e critério de conclusão gera execução. Aprendi também que o assistente precisa dizer quando não conseguiu — um “não enviado” honesto vale mais do que uma confirmação falsa, porque é sobre esse estado real que a próxima decisão é tomada.

## Texto pronto para colar na entrega da DIO

**Campo “Repositório”:** cole o link completo do seu repositório com este arquivo publicado — por exemplo, o README do projeto no GitHub.

**Campo “Descrição”:**

> Projeto Final da trilha de AI Agents: criei um assistente de planejamento com IA que transforma qualquer objetivo — de estudo, carreira ou negócio — em um plano executável. O assistente trabalha com cinco habilidades que eu escrevi e testei: (1) esclarecer e registrar um objetivo, (2) transformar o objetivo em plano de ação com custo monetário e tempo investido, (3) adaptar o plano à rotina com blocos e notificações na agenda, (4) antecipar obstáculos e definir alternativas com regra de parada, e (5) revisar o progresso revalidando o que foi feito antes de continuar. A documentação em Markdown traz a demonstração com tarefas reais que construí com o assistente: minha rotina de segunda a quinta (inglês, estudo de IA, leitura, treino e limite inegociável de saída às 18h), o plano de 36 meses para concorrer a uma vaga no mercado financeiro dos EUA atendendo brasileiros e latinos — com custos por etapa, cerca de 1.050 horas estimadas e as rotas de visto para mim e para minha família —, a agenda de contatos do dia seguinte e a limpeza do Instagram com escopo fechado, revalidação da lista e parada no limite da plataforma. O projeto mostra, na prática, como eu ensino uma IA a seguir o meu planejamento: instrução clara, escopo definido e estado sempre reportado como feito, restante, bloqueado ou não enviado.

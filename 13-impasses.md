# Capítulo 13 — Impasses (*deadlocks*)

Quando uma tarefa espera por recurso, normalmente outra o libera e ela continua. O impasse é o caso em que essa expectativa não pode se cumprir: as próprias tarefas bloqueadas formam a cadeia que deveria liberar os recursos. Este capítulo ensina a reconhecer a situação, representá-la em grafo e decidir entre quatro políticas de tratamento. O raciocínio mais importante é separar **prevenir por regra estrutural**, **avaliar pedidos antes de concedê-los** e **detectar para recuperar depois**.

## 13.1 Exemplo e definição

Um **impasse** ocorre quando um conjunto de tarefas fica bloqueado e cada uma aguarda um evento que só outra tarefa do conjunto pode produzir. Exemplo: T1 trava a conta A e pede B; T2 trava B e pede A. Nenhuma libera a trava que a outra precisa. Tarefas externas que precisem desses recursos também podem ficar bloqueadas. **Inanição** é diferente: uma tarefa pode esperar indefinidamente mesmo que outras continuem progredindo, por falta de justiça.

### Um exemplo desenvolvido

Suponha dois mutexes `A` e `B`. T1 executa `lock(A); lock(B)` e T2 executa `lock(B); lock(A)`. O escalonamento pode deixar T1 com A e T2 com B; em seguida cada uma dorme esperando o mutex da outra. Nenhuma consegue executar o trecho que libera o recurso. O problema não depende de CPU lenta ou de aguardar tempo suficiente. Se ambas seguirem a **mesma ordem**, por exemplo A antes de B, a segunda tarefa pode esperar por A, mas a primeira consegue adquirir B e terminar; o ciclo desaparece.

Isso ajuda a distinguir os termos. Em **impasse**, as tarefas do conjunto não progridem sem intervenção externa. Em **inanição**, outras tarefas avançam, mas uma é continuamente ultrapassada. Em **livre espera** (*livelock*), tarefas continuam executando e mudando de estado, porém repetem tentativas sem realizar trabalho útil. Um *timeout* pode detectar demora, mas não prova impasse: a operação pode simplesmente estar lenta.

## 13.2 As quatro condições de Coffman

Todas são **necessárias** para que um impasse seja possível:

1. **Exclusão mútua:** há recurso que só uma tarefa pode usar de cada vez.
2. **Posse e espera:** uma tarefa retém recursos enquanto pede outros.
3. **Não preempção:** recursos não podem ser retirados à força; o detentor deve liberá-los.
4. **Espera circular:** T1 espera recurso de T2, T2 de T3, ..., Tn de T1.

Quebrar qualquer uma impede o impasse. Essas condições descrevem uma possibilidade; em um grafo com **uma instância por tipo de recurso**, um ciclo de espera caracteriza impasse. Com **múltiplas instâncias**, um ciclo pode existir sem impasse, pois outra instância pode ser liberada por tarefa fora do ciclo.

## 13.3 Grafo de alocação de recursos

Represente tarefas por círculos e tipos de recurso por retângulos; pontos no retângulo são instâncias. **Tarefa → recurso** significa pedido pendente; **recurso/instância → tarefa** significa alocação. Para analisar, siga as setas, encontre ciclos e verifique quantas instâncias existem. Sem ciclo, não há impasse. Com uma instância por tipo, ciclo implica impasse. Com múltiplas, examine se uma tarefa pode terminar e liberar uma instância, desfazendo a cadeia. Um grafo de espera entre tarefas é uma simplificação útil quando cada recurso tem uma instância.

### Como analisar um grafo sem concluir cedo demais

**Procedimento para recursos de instância única:** marque cada recurso alocado e cada pedido pendente. A partir de uma tarefa bloqueada, siga seu pedido até o recurso e deste até a tarefa que o detém. Se voltar à tarefa inicial, todas no ciclo aguardam algo retido no ciclo: impasse. Com múltiplas instâncias, pergunte primeiro se há tarefa que consegue completar com as unidades atualmente disponíveis. Se houver, “execute” essa tarefa no papel, devolva suas instâncias e repita. Se o processo desbloqueia todas, o ciclo inicial não representava impasse. Se sobra um conjunto que não pode terminar nem obter recursos, ele está bloqueado.

As quatro condições de Coffman não são quatro **causas independentes** que precisam ser corrigidas uma por uma. Elas descrevem a estrutura necessária ao problema. Quebrar uma só basta para evitar que o ciclo se forme. Ordenação global de travas costuma ser atraente porque conserva exclusão e posse de vários recursos, alterando apenas a possibilidade de esperar em ciclo. Exigir todos os recursos no início elimina posse e espera, mas pode manter recursos ociosos por muito tempo.

Desenhe uma seta de tarefa para recurso quando há pedido ainda não satisfeito e de instância de recurso para tarefa quando ela o detém. Siga as setas até ver se retorna ao ponto inicial. Se cada tipo tem uma instância, o ciclo fecha uma cadeia sem saída. Se há duas impressoras equivalentes, uma tarefa fora do ciclo pode terminar e devolver uma delas; o ciclo desenhado pode ser desfeito. Por isso, com múltiplas instâncias, identifique também quem consegue terminar com os recursos disponíveis, simule sua liberação e repita. Esse é o raciocínio por trás de algoritmos de detecção e do teste de estado seguro.

## 13.4 Estratégias de tratamento

| Estratégia | Como funciona | Vantagem | Custo/limitação |
|---|---|---|---|
| Ignorar | Não há tratamento geral; aplicação lida com falhas quando necessário | Sem custo contínuo; frequente em SO de uso geral | Impasses podem exigir reinício ou intervenção. |
| Prevenir | Impor regras que eliminem ao menos uma condição de Coffman | Impasse impossível se regras forem cumpridas | Pode restringir programação e reduzir uso dos recursos. |
| Impedir/evitar | Antes de conceder recurso, verificar se o novo estado continua seguro | Aproveita mais recursos que regras rígidas | Precisa saber demandas futuras e fazer verificações. |
| Detectar e resolver | Permitir alocações; procurar impasses e desfazê-los | Não restringe pedidos de antemão | Detecção custa; recuperação perde trabalho. |

### Prevenção: qual condição quebrar?

- **Exclusão mútua:** compartilhar recurso quando possível ou mediar seu uso, como *spooling* de impressão; inaplicável a muitos recursos modificáveis.
- **Posse e espera:** pedir todos os recursos de uma vez, ou liberar os já detidos antes de pedir outros; pode reter recursos cedo demais e reduzir utilização. Um *timeout* com liberação e nova tentativa também pode ajudar, desde que haja tratamento correto do estado.
- **Não preempção:** retirar e restaurar depois recursos cujo estado pode ser salvo, como páginas de memória; retirar trava de arquivo/estrutura parcialmente alterada pode corromper dados.
- **Espera circular:** impor ordem global a recursos e adquiri-los sempre nessa ordem, por exemplo, primeiro a conta de menor identificador. Costuma ser uma mudança simples e eficaz no código.

### Impedimento: estados seguros e algoritmo do banqueiro

Um estado é **seguro** se existe alguma sequência de término das tarefas na qual cada uma recebe os recursos que ainda pode precisar, termina e libera os que detém. Um estado inseguro **não é necessariamente um impasse agora**; pode evoluir para um. O algoritmo do banqueiro só concede uma requisição se, após a concessão hipotética, ainda existir sequência segura. Em problemas numéricos, calcule `necessidade = máximo - alocado`, inicie `disponível`, encontre uma tarefa com `necessidade ≤ disponível`, simule seu término somando seus recursos alocados ao disponível e repita. Se todas terminam, a sequência é segura. A técnica é pouco prática quando demandas máximas e futuras são desconhecidas ou variáveis.

### Detecção e resolução

Acompanhe alocações e pedidos e busque dependências cíclicas; com múltiplas instâncias, um ciclo por si só não decide o caso. Verificar com muita frequência aumenta o custo; verificar raramente prolonga o bloqueio. Depois de identificar o impasse, pode-se **encerrar uma ou mais tarefas** para liberar recursos ou fazer **rollback** para um estado salvo e tentar novamente. A escolha da vítima considera trabalho já feito, recursos retidos, impacto e risco de repetir a mesma vítima. Rollback exige checkpoints e nem toda ação externa (por exemplo, envio de dados) pode ser desfeita. Bancos de dados são um uso típico de detecção e recuperação em transações.

### Segurança, prevenção e recuperação em detalhes

**Exemplo de estado seguro:** há uma unidade de recurso disponível. T1 detém uma e precisa de mais uma para terminar; T2 detém zero e precisa de uma. O sistema pode atender T2 primeiro; T2 termina e devolve sua unidade, permitindo que T1 obtenha a que falta. Existe uma ordem de término, logo o estado é seguro. Se um pedido concedido consumisse a última unidade sem deixar qualquer tarefa capaz de terminar, o estado seria inseguro, mesmo que ainda não houvesse tarefa formalmente em impasse. O banqueiro testa essa possibilidade antes de confirmar a concessão.

Para comparar políticas, pense **quando** se paga o custo. Prevenção paga em flexibilidade do desenho; evitação paga por pedido, ao testar segurança e exigir máximos futuros conhecidos; detecção paga periodicamente para achar ciclos e depois paga perda de trabalho na recuperação; ignorar não paga custo contínuo, mas deixa o risco para aplicações e operadores. A escolha depende do tipo de recurso e do prejuízo de uma parada, não existe política universalmente melhor.

Na **prevenção**, a decisão vem do desenho do sistema: regras como ordem global de travas ou aquisição de tudo antes de começar. Não se analisa o estado a cada pedido. Na **evitação/impedimento**, cada concessão é avaliada: mesmo que o recurso esteja disponível agora, o pedido pode ser adiado se deixar o sistema sem uma sequência segura. “Inseguro” não quer dizer “já está em impasse”; significa que o SO não consegue garantir que todos terminarão se exigirem suas demandas máximas. Para o banqueiro, mantenha matrizes de **máximo**, **alocado** e **necessidade = máximo − alocado**, além do vetor **disponível**. Escolha uma tarefa cuja necessidade caiba no disponível, suponha que ela termine e devolva o que possui; se todas puderem ser escolhidas, a concessão é segura.

Na **detecção**, o sistema aceita o risco, registra alocações e procura um conjunto bloqueado. Depois, eliminar tarefas libera recursos mas perde trabalho; rollback exige pontos de restauração e pode repetir o mesmo impasse se nada mudar. A escolha da vítima deve considerar custo de reinício, recursos que serão liberados e impacto. Ignorar o problema é razoável em certos sistemas de uso geral quando o custo permanente de controle seria maior que o risco, mas aplicações que usam múltiplos recursos precisam de um protocolo próprio. Uma solução prática muito comum é ordenar todas as travas e liberar em ordem inversa.

## Construindo uma resposta discursiva

Defina o impasse; ilustre com duas tarefas e duas travas; explique individualmente as quatro condições; compare ignorar, prevenir, impedir e detectar/recuperar com uma vantagem e uma desvantagem de cada. Se houver grafo, confira primeiro a quantidade de instâncias antes de concluir que um ciclo é impasse.

**Fontes:** Maziero, *Sistemas Operacionais: Conceitos e Mecanismos*, cap. 13, pp. 148–159; lista de exercícios e prova anterior da disciplina.

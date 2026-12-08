# Capítulo 10 — Coordenação entre tarefas

## 10.1 O problema da concorrência

Tarefas concorrentes podem executar em qualquer entrelaçamento. Se acessam o mesmo dado, o resultado pode depender da ordem de execução. Em um depósito `saldo += valor`, a leitura do saldo, a soma e a escrita são passos distintos; duas tarefas podem ler o mesmo saldo antigo e uma atualização se perder. Isso é uma **condição de disputa** (*race condition*): o resultado muda conforme o escalonamento, mesmo que cada tarefa, isoladamente, esteja correta. Multiprocessadores tornam possível a execução simultânea real, mas o problema também ocorre em um único processador por trocas de contexto.

**Condições de Bernstein.** Para duas tarefas `P` e `Q`, sejam `L(P)` e `E(P)` os conjuntos de dados lidos e escritos por `P`. Elas podem executar independentemente se:

- `E(P) ∩ L(Q) = ∅`;
- `L(P) ∩ E(Q) = ∅`;
- `E(P) ∩ E(Q) = ∅`.

Leituras simultâneas são seguras; conflitos de leitura/escrita ou escrita/escrita exigem coordenação. As condições consideram os dados efetivamente compartilhados e ajudam a localizar dependências.

**Seção crítica** é o trecho que acessa estado compartilhado suscetível a disputa. Seções críticas relacionadas devem executar com **exclusão mútua**: no máximo uma tarefa por vez. Protege-se a operação completa de leitura, alteração e escrita, e não somente a instrução final.

## 10.2 Exclusão mútua

Uma tarefa chama `enter()` antes e `leave()` depois da seção crítica. Uma solução adequada deve oferecer: (1) exclusão mútua; (2) espera limitada, evitando inanição; (3) independência de tarefas que não querem entrar; (4) independência de velocidade, temporização e número de processadores.

| Abordagem | Ideia | Limitação principal |
|---|---|---|
| Inibir interrupções | Impedir preempção durante a seção crítica | Operação privilegiada, atrasa E/S, pode travar o sistema e não basta para impedir outro processador de acessar o dado. |
| Trava trivial | `while (busy) {}` e depois `busy = 1` | Teste e atribuição são separados: duas tarefas podem observar `busy = 0` e ambas entrar. Também há espera ocupada. |
| Alternância estrita | Variável `turn` define de quem é a vez | Exclui acesso simultâneo, mas uma tarefa pode ficar parada esperando outra que nem deseja entrar; viola independência. |
| Peterson (duas tarefas) | Combina intenção de entrar (`wants`) e desempate (`turn`) | Satisfaz exclusão e espera limitada sob seu modelo, mas usa espera ocupada e pressupõe operações/ordenação de memória adequadas. |
| Operações atômicas | Instruções como `test-and-set`, `compare-and-swap` e `exchange` fazem teste e alteração indivisíveis | Permitem construir *spinlocks*, mas quem espera consome CPU. |

No **algoritmo de Peterson**, a tarefa `i` marca `wants[i] = true`, dá a vez à outra (`turn = j`) e espera enquanto `wants[j] && turn == j`. Ao sair, marca `wants[i] = false`. Se ambas querem entrar, `turn` desempata; se só uma quer, ela prossegue. É uma solução conceitual para duas tarefas, não uma receita para implementar travas comuns sem considerar o modelo de memória da plataforma.

Uma instrução atômica como `test-and-set(lock)` devolve o valor antigo e coloca a trava em ocupado em uma única operação. Assim, duas tarefas não podem adquirir a mesma trava ao mesmo tempo. **Espera ocupada** pode ser apropriada para trechos curtíssimos no núcleo ou quando dormir/acordar custaria mais; é ruim para esperas longas e aplicações, pois desperdiça tempo de processador.

## 10.3 Problemas das soluções com espera ocupada

- **Ineficiência:** tarefas aguardando repetem o teste continuamente.
- **Injustiça:** muitas travas simples não asseguram ordem de chegada; uma tarefa pode sofrer inanição.
- **Dependência:** na alternância estrita, o progresso de uma tarefa depende da outra mesmo quando ela não disputa o recurso.

Semáforos, mutexes e variáveis de condição do capítulo seguinte permitem suspender a tarefa enquanto aguarda.

## Construindo o raciocínio de concorrência

Considere duas tarefas que executam `x = x + 1`, com `x = 0`. Cada uma lê `x`, calcula `x + 1` e grava o resultado. A sequência `T1 lê 0; T2 lê 0; T1 grava 1; T2 grava 1` termina em 1, embora tenham ocorrido dois incrementos. Não é necessário que as tarefas estejam literalmente ao mesmo tempo na CPU: uma troca de contexto entre leitura e gravação basta. Um teste que passa repetidamente não prova a ausência do problema, pois o entrelaçamento defeituoso pode ser raro.

Para localizar uma seção crítica, anote **qual estado é compartilhado** e **quais invariantes devem valer**. Em uma conta, o invariante pode ser “o saldo reflete todos os depósitos concluídos”. A proteção deve envolver toda a operação que lê e altera o saldo. Se a tarefa também atualiza um histórico que precisa concordar com o saldo, ambos devem ser tratados como uma transação lógica; proteger só um deles mantém uma inconsistência possível. Por outro lado, partes independentes, como a preparação de uma mensagem privada da tarefa, ficam fora da trava para reduzir contenção.

As condições de Bernstein oferecem um teste formal de independência. Se `P` lê `a` e escreve `b`, enquanto `Q` lê `c` e escreve `d`, e nenhum desses conjuntos se cruza de modo conflitante, suas execuções podem ser intercaladas sem alterar o resultado. Quando há interseção, isso **não prova** que haverá erro: indica uma dependência que exige examinar a ordem das operações e, talvez, sincronizar. Duas tarefas que apenas leem a mesma tabela são um exemplo seguro.

## Por que cada tentativa de exclusão funciona ou falha

Na trava trivial, `while (busy) {}` observa o valor, mas a atribuição posterior `busy = 1` é outra instrução. Ambas as tarefas podem passar pelo teste antes que qualquer uma grave 1. Tornar a variável `volatile` não converte esse par em operação atômica. A alternância estrita evita isso ao definir um único dono do turno, mas erra no critério de progresso: se o turno é de T2 e T2 nunca mais tenta entrar, T1 pode esperar indefinidamente com a seção crítica vazia.

Peterson combina dois dados. `wants[i]` informa intenção; `turn` decide quem cede quando os dois querem. Se apenas T1 quer entrar, `wants[T2]` é falso e T1 passa. Se ambos querem, a última escrita em `turn` deixa um deles esperando e o outro entra. Quando o primeiro sai, limpa sua intenção e o outro avança. O algoritmo ilustra exclusão, progresso e espera limitada para duas tarefas sob hipóteses de memória sequencialmente consistente; processadores e compiladores atuais exigem primitivas de sincronização apropriadas para preservar essas hipóteses.

Operações atômicas de hardware resolvem a janela entre testar e alterar. Em `test-and-set`, o valor antigo e a marcação de ocupado são uma operação indivisível. Um *spinlock* repete a tentativa até obter a trava. Isso não elimina automaticamente inanição ou impasse, e o custo cresce se a tarefa detentora ficar bloqueada ou perder a CPU. Desabilitar interrupções pode ser recurso interno de trechos curtíssimos do núcleo em um processador, mas não impede que outra CPU execute em paralelo e não é solução geral para aplicações.

## Erros que aparecem em exercícios

**Condição de disputa** trata da correção do resultado; **inanição** trata de uma tarefa que não progride enquanto outras progridem; **impasse** trata de tarefas que aguardam umas às outras sem saída. Exclusão mútua sozinha não garante justiça. Para avaliar uma solução, procure um entrelaçamento adverso, pergunte se uma tarefa desinteressada pode bloquear as demais e verifique se o resultado depende de velocidades relativas.

## Exercícios de fixação

1. Explique por que `saldo += x` pode perder atualizações e identifique toda a seção crítica.
2. Distinga condição de disputa, exclusão mútua, espera ocupada e inanição.
3. Mostre o entrelaçamento que invalida a trava trivial e por que alternância estrita impede progresso.

**Fonte:** Maziero, *Sistemas Operacionais: Conceitos e Mecanismos*, cap. 10, pp. 112–122.

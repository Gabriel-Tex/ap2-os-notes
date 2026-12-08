# Capítulo 12 — Problemas clássicos de coordenação

Os mecanismos de coordenação ficam mais claros quando aplicados a situações concretas. Em todos os problemas deste capítulo, comece definindo o estado compartilhado e as regras que nunca podem ser violadas. Depois identifique quem pode mudar cada estado e quem deve esperar por essa mudança. Só então escolha semáforos, mutexes ou condições e seus valores iniciais. O objetivo não é decorar pseudocódigos: pequenas trocas na ordem das operações podem transformar uma solução correta em disputa, inanição ou impasse.

Estes problemas combinam **exclusão mútua** (integridade do estado) e **sincronização** (esperar que algo aconteça). Na prova anterior, produtor/consumidor e leitores/escritores foram questões discursivas; a lista também cobra ordenação de `down`/`up`, variáveis de condição, filósofos e selvagens.

## 12.1 Produtores e consumidores

Produtores inserem dados em um buffer compartilhado; consumidores os retiram. É preciso impedir: (1) acesso simultâneo aos índices/posições, que causa disputa; (2) inserção com buffer cheio, que sobrescreve itens; (3) retirada com buffer vazio, que lê dado inexistente. Para buffer de **N posições**, use `mutex = 1`, `vagas = N`, `itens = 0`:

```text
produtor:                         consumidor:
    produzir(x)                       down(itens)
    down(vagas)                        down(mutex)
    down(mutex)                        x = retirar()
    inserir(x)                         up(mutex)
    up(mutex)                          up(vagas)
    up(itens)                          consumir(x)
```

**Ordem crucial:** esperar por vaga/item **antes** de obter o mutex. Se o consumidor fizer `down(mutex)` e depois `down(itens)` com buffer vazio, dormirá segurando a trava; o produtor precisará dela para inserir, formando impasse. O caso simétrico ocorre se o produtor segurar a trava enquanto espera vaga em buffer cheio. A inserção/retirada e os índices ficam na seção crítica; produção e consumo dos dados ficam fora dela.

**Com variáveis de condição**, proteja contador, posições e buffer pelo mesmo mutex. O produtor espera em `nao_cheio` enquanto `count == N`; insere, incrementa e sinaliza `nao_vazio`. O consumidor espera em `nao_vazio` enquanto `count == 0`; retira, decrementa e sinaliza `nao_cheio`. `wait` solta o mutex enquanto dorme e o readquire ao acordar. Reavalie em `while`. Em monitor Java com múltiplos produtores e consumidores e uma só fila de espera, `notify()` pode acordar uma tarefa do tipo errado; `notifyAll()` mais teste em `while`, ou filas de condição separadas, evitam esse risco.

### Análise completa do buffer limitado

**Simulação com N = 2:** no início `(vagas,itens) = (2,0)`. Um produtor faz `down(vagas)` e insere A sob mutex; depois `up(itens)`, ficando `(1,1)`. Outro produtor insere B, ficando `(0,2)`. Um terceiro produtor para em `down(vagas)` e **não possui o mutex**. Um consumidor consegue obter `itens`, retirar A e anunciar `vaga`; o terceiro acorda. Esse pequeno exemplo mostra por que os semáforos contam capacidades e por que a espera por capacidade deve ocorrer fora da região crítica. Se dois consumidores retirarem ao mesmo tempo sem o mutex, ambos podem observar o mesmo índice de leitura e duplicar/perder um item.

No monitor, o contador `count` substitui a necessidade de confiar em dois contadores de semáforos como representação do estado: o produtor testa `count < N`, o consumidor testa `count > 0`. As variáveis `nao_cheio` e `nao_vazio` apenas guardam **filas de tarefas**, não quantidades. Após inserir, o estado mudou em favor dos consumidores; após retirar, mudou em favor dos produtores. Acordar a classe errada pode deixar todas as tarefas esperando apesar de existir trabalho possível.

Há dois problemas independentes. **Integridade:** duas tarefas não podem alterar simultaneamente a estrutura do buffer e seus índices. **Disponibilidade:** produtor só insere quando há vaga; consumidor só retira quando há item. Os três semáforos representam essas três responsabilidades. Seus valores iniciais decorrem do estado inicial: ninguém está na seção crítica (`mutex = 1`), buffer vazio (`itens = 0`) e N vagas (`vagas = N`). Se forem inseridos k itens, o invariante é `itens + vagas = N`, considerando o estado estável entre operações. A ordem dos sinais importa: um produtor anuncia `item` **depois** de inseri-lo; o consumidor anuncia `vaga` **depois** de retirar.

Faça a simulação de borda. Com buffer vazio, consumidor bloqueia em `itens` sem possuir `mutex`; produtor pode entrar, inserir e acordá-lo. Com buffer cheio, produtor bloqueia em `vagas` sem possuir `mutex`; consumidor pode retirar. Se alguém inverter a ordem e esperar por recurso enquanto segura `mutex`, bloqueia justamente a tarefa que produziria esse recurso. Com múltiplos produtores/consumidores, o mesmo protocolo continua válido porque o mutex cobre índices e conteúdo, e os semáforos contam unidades.

Na versão com condições, o estado é `0 ≤ count ≤ N`. Produtor faz `while (count == N) wait(nao_cheio, m)`; consumidor faz `while (count == 0) wait(nao_vazio, m)`. A espera libera `m`, permitindo que a outra classe mude o estado. Sinais cruzados são essenciais: ao **inserir**, avise quem espera **item**; ao **retirar**, avise quem espera **vaga**. Um `signal(nao_vazio)` do consumidor pode deixar um produtor dormindo quando abriu uma vaga. O `while` protege contra acordar sem que o predicado continue válido.

## 12.2 Leitores e escritores

Vários leitores podem ler simultaneamente. Um escritor precisa de acesso exclusivo, sem leitores nem outro escritor. Um mutex único resolve a correção, mas serializa leituras desnecessariamente.

Na **prioridade aos leitores** descrita no livro, um mutex protege o contador de leitores (`mcont`) e outro protege a área (`marea`). O primeiro leitor adquire `marea`; leitores seguintes entram em paralelo; o último leitor libera `marea`. O escritor adquire `marea` sozinho. Se novos leitores continuarem chegando, o contador pode nunca voltar a zero e o escritor sofre **inanição**.

| Política | Regra após um escritor começar a esperar | Benefício | Risco |
|---|---|---|---|
| Prioridade a leitores | Novos leitores ainda podem entrar | Alta concorrência de leitura | Escritores podem sofrer inanição. |
| Prioridade a escritores | Novos leitores aguardam; escritores pendentes passam primeiro | Escritores não ficam atrás de um fluxo contínuo de leitores | Leitores podem sofrer inanição. |
| Equitativa / fila | Pedidos são atendidos em ordem, com lotes compatíveis de leitores | Evita ultrapassagens indefinidas | Mais controle e possível espera maior. |

**Cenário de prova:** L1 e L2 estão lendo, E1 espera, L3 chega. Com prioridade aos leitores, L3 pode entrar e E1 só entra depois que o último leitor sair. Com prioridade aos escritores, L3 espera; E1 entra após L1 e L2. Com fila equitativa, E1 conserva sua posição antes de L3, conforme a política de agrupamento de leitores.

### Análise de justiça em leitores e escritores

Para derivar a solução de leitores, imagine que `num_leitores` passa de 0 para 1: nesse instante é preciso impedir escritores, então o primeiro leitor adquire `marea`. A passagem de 1 para 2 não exige nova aquisição; os leitores compartilham a área. Quando o contador volta a 0, o último libera `marea`. Todas as mudanças do contador precisam ocorrer sob `mcont`; caso contrário, dois leitores podem acreditar que ambos são o primeiro, ou que ambos são o último. Enquanto um escritor possui `marea`, nenhum leitor pode completar sua entrada na área.

O preço de uma política se vê com chegadas contínuas. Na preferência a leitores, se há sempre pelo menos um lendo, o escritor nunca encontra `num_leitores == 0`. Na preferência a escritores, se sempre há escritor pendente e novos leitores são barrados, leitores podem esperar sem limite. Uma fila por ordem de chegada evita esse tipo de ultrapassagem, mas precisa preservar o paralelismo entre leitores compatíveis. Essa discussão é sobre **progresso/justiça**, não sobre a correção básica de exclusão.

O requisito de correção é: ou há um escritor, ou há um ou mais leitores; nunca ambos. A solução simples com mutex satisfaz isso, mas desperdiça paralelismo entre leitores. Na solução de preferência a leitores, o **primeiro** leitor trava a área e o **último** a libera. O contador e o teste “sou o primeiro/último?” devem ser protegidos por outro mutex, pois dois leitores poderiam tomar a mesma decisão incorretamente. O escritor usa a trava da área. Se leitores continuam chegando antes de o último sair, o escritor pode esperar para sempre.

Preferência a escritores precisa impedir a entrada de **novos** leitores depois que um escritor se anuncia; leitores que já estavam dentro terminam, e o escritor entra. Isso evita a inanição do escritor, mas uma fila contínua de escritores pode impedir leitores. Uma política equitativa usa uma fila ou porta de entrada que impede ultrapassagem indefinida. “Justa” não significa necessariamente alternar um leitor e um escritor: leitores consecutivos podem ser atendidos juntos. Em uma questão, desenhe a linha do tempo de chegadas e saídas; dizer apenas que “o escritor tem prioridade” sem explicar se novos leitores entram costuma ser insuficiente.

## 12.3 O jantar dos selvagens

Há M porções num caldeirão. Só um selvagem pode **servir-se** por vez, mas vários podem **comer** ao mesmo tempo. Ninguém pode servir-se quando vazio; o cozinheiro só reabastece quando vazio. Uma solução usa mutex do caldeirão e dois semáforos inicialmente zero: `vazio` (pedido ao cozinheiro) e `cheio` (aviso de reposição). O selvagem obtém o mutex; se não há porções, sinaliza `vazio` e espera `cheio`; retira uma porção, solta o mutex e come. O cozinheiro espera `vazio`, coloca M porções e sinaliza `cheio`. Nesse arranjo, só um selvagem por vez pode pedir reposição; o cozinheiro nunca enche um caldeirão que ainda contém porções. O mutex permanece com o selvagem durante a espera, mas o cozinheiro não precisa dele para reabastecer; essa hipótese é essencial para não criar impasse.

## 12.4 O jantar dos filósofos

Cinco filósofos compartilham cinco palitos; cada um precisa dos dois adjacentes para comer. Vizinhos não comem simultaneamente; no máximo **dois** dos cinco podem comer ao mesmo tempo. Se todos pegarem primeiro o palito à direita e depois esperarem o da esquerda, cada um segura um recurso e espera outro: há **impasse**. Uma solução que evita impasse ainda pode causar **inanição** se algum filósofo for continuamente ultrapassado.

Soluções: limitar a quatro o número de filósofos que tentam pegar palitos simultaneamente; ordenar globalmente os palitos e sempre pedir o de menor número primeiro; fazer um filósofo inverter a ordem de aquisição; ou usar um monitor/árbitro que só concede os dois palitos quando ambos estão disponíveis. A ordenação e a inversão quebram a espera circular; o limite de quatro impede que todos segurem um palito ao mesmo tempo. Um árbitro que serializa todo o jantar é correto, mas perde paralelismo. Justiça requer também uma política de atendimento que impeça inanição.

### Selvagens e filósofos como padrões gerais

O caldeirão dos selvagens é um buffer de lotes. O cozinheiro produz **M porções de uma vez**, somente quando o contador chega a zero; cada selvagem consome uma. O mutex torna atômico observar zero, acordar o cozinheiro, esperar a reposição e decrementar. Isso garante um único pedido de reabastecimento por caldeirão vazio. Comer ocorre fora do mutex para permitir paralelismo. O cozinheiro não pode precisar desse mesmo mutex enquanto o selvagem aguarda com ele; caso contrário, haveria impasse.

Nos filósofos, o problema não é só impedir que vizinhos usem o mesmo palito. A estratégia ingênua faz cada filósofo segurar um palito enquanto espera o outro, formando um ciclo. As quatro condições de Coffman aparecem: palitos exclusivos, posse e espera, ausência de retirada forçada e ciclo de espera. Um limite de quatro pretendentes elimina a configuração em que os cinco seguram um palito; uma ordem global elimina o ciclo. Ainda assim, um filósofo pode ser repetidamente ultrapassado. Uma solução plenamente satisfatória precisa de política de justiça, como fila de solicitações ou concessão pelo monitor. Cinco filósofos em círculo formam um ciclo ímpar; por isso no máximo dois pares não adjacentes podem comer simultaneamente.

## Exercícios de fixação

1. Escreva valores iniciais e pseudocódigo do buffer limitado; explique por que trocar `down(item)` com `down(mutex)` pode travar o sistema.
2. Compare as três políticas de leitores/escritores quanto a concorrência e inanição.
3. Identifique as condições de impasse no jantar dos filósofos e diga qual delas cada solução elimina.

**Fontes:** Maziero, *Sistemas Operacionais: Conceitos e Mecanismos*, cap. 12, pp. 134–147; lista de exercícios e duas provas da disciplina.

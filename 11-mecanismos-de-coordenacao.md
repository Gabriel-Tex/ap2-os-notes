# Capítulo 11 — Mecanismos de coordenação

No capítulo anterior, soluções com testes repetidos conseguiam, em certas condições, impedir acessos simultâneos, mas gastavam CPU e podiam ser injustas. Agora entram mecanismos oferecidos pelo SO e pelas bibliotecas para **bloquear** uma tarefa até haver recurso ou evento. A ideia central é distinguir três necessidades: proteger um estado, contar unidades disponíveis e aguardar que um predicado sobre esse estado se torne verdadeiro. Sem essa distinção, é fácil usar um mutex como aviso ou uma variável de condição como se armazenasse itens, produzindo impasses ou sinais perdidos.

## 11.1 Semáforos

Um **semáforo** mantém um contador e uma fila de tarefas à espera. Suas operações são atômicas:

- `down(s)` / `wait` / `P`: solicita uma unidade; se indisponível, bloqueia a tarefa até poder prosseguir.
- `up(s)` / `post` / `V`: devolve uma unidade ou acorda uma tarefa à espera.

O valor inicial determina o uso: `1` dá exclusão mútua; `N` representa N unidades de um recurso; `0` representa um evento ainda não ocorrido. Em um semáforo de contagem, `down` precede o uso do recurso e `up` sucede sua liberação. Em sincronização de ordem, uma tarefa faz `up` para anunciar um evento e outra faz `down` antes de prosseguir. Nunca se deve confundir o contador com o dado protegido.

```text
semaforo pronto = 0
T1: fazer_A(); up(pronto)
T2: down(pronto); fazer_B()   // B só ocorre depois de A
```

O bloqueio evita espera ocupada. A fila FIFO descrita no livro dá justiça; implementações com escolha arbitrária de quem acorda (*semáforos fracos*) não garantem isso. `up` não exige necessariamente que a mesma tarefa tenha feito `down`, motivo pelo qual semáforos também servem para sinalizar eventos. Operações mal ordenadas podem gerar impasses; esquecer `up` retém o recurso e `up` em excesso pode quebrar a exclusão.

### Entendendo as primitivas por meio de recursos e eventos

Uma forma segura de escolher o valor inicial é desenhar o **estado antes de qualquer tarefa executar**. Há uma impressora livre? `sem_impressora = 1`. Há cinco buffers livres? `livres = 5`. O resultado ainda não foi produzido? `resultado_pronto = 0`. Cada `down` precisa corresponder a uma concessão e cada `up` a uma devolução ou anúncio legítimo. Se houver um `up` a mais no semáforo de exclusão, duas tarefas poderão entrar; se faltar um, alguma ficará bloqueada sem necessidade. Para coordenação de ordem, o produtor pode fazer `up` antes de o consumidor chegar: o semáforo registra o evento para consumo posterior.

Semáforos não conhecem a semântica dos recursos. `down(itens)` reduz a contagem, mas não retira um objeto do buffer; essa ação precisa ocorrer sob a proteção adequada. Do mesmo modo, `up(vagas)` não abre uma vaga se o programa esqueceu de remover o item. Por isso, ao ler pseudocódigo, mantenha um quadro com **estado real** (itens do buffer), **contadores de semáforo** e **tarefas bloqueadas**. A sincronização está correta quando esses três aspectos concordam em todos os estados estáveis.

Imagine um estacionamento com três vagas. O semáforo `vagas = 3` representa unidades disponíveis. Cada carro executa `down(vagas)` antes de entrar e `up(vagas)` ao sair. Três carros passam; o quarto dorme. Já para garantir que B execute somente depois de A, o semáforo começa em **zero**: A produz o evento com `up`, e B aguarda com `down`. O semáforo guarda esse aviso; se A sinaliza antes de B esperar, B poderá passar depois. Essa memória de sinais distingue semáforo de variável de condição.

Uma implementação pode representar o contador de maneiras diferentes (inclusive com valores negativos para indicar esperas), mas a visão útil é: uma operação de aquisição só retorna quando o recurso ou evento foi concedido. As alterações de contador e fila precisam ser atômicas. Em semáforos fortes, a fila FIFO evita ultrapassagem permanente; em semáforos fracos, o escalonamento pode acordar outra tarefa e a justiça não é garantida. **Semáforo binário** tem valores úteis 0/1, mas não deve ser confundido automaticamente com mutex: mutex costuma ter regras de propriedade e deve ser liberado por quem o adquiriu.

## 11.2 Mutexes

Um **mutex** é uma trava para proteger uma seção crítica: `lock(m)` antes e `unlock(m)` depois. Em geral, é adquirido e liberado pela mesma tarefa. Diferentemente do semáforo contador, seu propósito é propriedade de acesso exclusivo, e não contabilizar N recursos ou anunciar um evento. A API POSIX inclui `pthread_mutex_init`, `pthread_mutex_lock`, `pthread_mutex_trylock`, `pthread_mutex_unlock` e `pthread_mutex_destroy`.

Mantenha a seção crítica curta e libere a trava em todos os caminhos de saída. Se uma tarefa bloqueia aguardando algo que só outra tarefa pode fazer usando o mesmo mutex, ocorre impasse.

## 11.3 Variáveis de condição

Uma **variável de condição** permite esperar por uma propriedade de um estado compartilhado sem testar em laço ocupando CPU. Ela não guarda o valor da condição e **não armazena sinais**. Deve ser usada junto de um mutex que proteja o estado observado.

```text
lock(m)
while (!condicao_do_estado):
    wait(cv, m)    // libera m e dorme atomicamente; ao acordar, retoma m
usar_ou_alterar_estado()
unlock(m)
```

Quem torna a condição verdadeira altera o estado sob o mutex e chama `signal(cv)` para acordar uma tarefa ou `broadcast(cv)` para acordar todas. `wait` precisa soltar a trava e dormir atomicamente, para não perder o aviso entre testar e adormecer. Use **`while`**, não `if`: ao acordar, a condição pode já ter mudado, sobretudo com várias tarefas. Em POSIX, `pthread_cond_wait`, `pthread_cond_signal` e `pthread_cond_broadcast` seguem a **semântica Mesa**: quem sinaliza continua executando e a tarefa acordada só entra depois de recuperar o mutex. Na semântica Hoare original, o controle é transferido imediatamente à tarefa acordada.

### Separando proteção do estado e espera pela condição

**Exemplo de sinal perdido:** o consumidor vê `count == 0`, solta o mutex e, antes de começar a dormir, o produtor insere item e sinaliza. Ninguém estava na fila da condição; o aviso desaparece. O consumidor dorme apesar de haver item. A operação `wait(cv,m)` impede essa janela porque a liberação do mutex e a entrada na fila formam uma ação atômica. Como a variável de condição não guarda o item nem o sinal, a decisão de continuar depende sempre de examinar `count` sob o mutex.

Com semântica Mesa, pense no sinal como “o mundo pode ter mudado”. Se dois consumidores acordam por `broadcast`, o primeiro adquire o mutex e retira o único item; o segundo, ao readquirir o mutex, deve voltar a dormir. Com `if`, ele tentaria retirar de buffer vazio. Essa é uma razão concreta para usar `while` em vez de uma regra decorada.

Considere um buffer com `count`. O mutex protege `count` e os índices contra disputa. A variável de condição serve para dormir enquanto `count == 0` ou `count == N`; ela não substitui o mutex nem contém `count`. O protocolo correto começa por `lock`, verifica o predicado em `while`, chama `wait` e só usa o buffer quando o predicado é verdadeiro. `wait(cv,m)` libera o mutex e enfileira a tarefa como uma ação indivisível; ao ser acordada, ela readquire o mutex antes de retornar. Se a tarefa simplesmente soltasse o mutex e só depois se registrasse na fila, um sinal nesse intervalo poderia ser perdido.

O sinal é uma **indicação de que vale a pena testar de novo**, não uma promessa de que a condição continua verdadeira. Na semântica Mesa, o sinalizador continua executando; outra tarefa pode adquirir o mutex ou consumir o item primeiro. Por isso o `while` é obrigatório. `signal` acorda uma tarefa; `broadcast` acorda todas, que disputarão o mutex e reavaliarão o predicado. Acordar todas pode custar mais, mas é necessário quando vários estados podem ter mudado ou não se sabe qual classe de tarefa deve prosseguir. Se ninguém espera, o sinal não fica armazenado.

## 11.4 Monitores

Um **monitor** encapsula dados compartilhados, operações sobre eles e uma trava que permite apenas uma operação interna por vez. Pode conter variáveis de condição para esperar estados específicos. O monitor protege automaticamente a exclusão na entrada/saída dos métodos; ainda é preciso definir corretamente as condições e preservar seus **invariantes** (propriedades que devem valer sempre que o monitor estiver disponível a outra tarefa). Em Java, métodos/blocos `synchronized` e `wait`/`notify`/`notifyAll` oferecem esse estilo.

| Necessidade | Mecanismo mais direto |
|---|---|
| Proteger atualização de um objeto | Mutex ou monitor |
| Contar N vagas ou itens | Semáforo contador |
| Aguardar uma condição sobre estado protegido | Variável de condição + mutex |
| Agrupar estado, operações e sincronização | Monitor |

### Monitores e invariantes

Um monitor concentra estado privado e métodos de acesso. A exclusão automática evita esquecer `lock` em um método, mas não resolve sozinho a coordenação de estados. Um monitor de conta pode exigir o invariante `saldo >= 0`; o método `sacar(v)` deve esperar enquanto `saldo < v` e, ao retornar de `wait`, conferir novamente. O método `depositar(v)` altera o saldo e sinaliza a condição. Cada método deve deixar o estado consistente antes de liberar a exclusão. Em Java, `wait`/`notify` precisam ser chamados possuindo o monitor correspondente; aplicações com vários predicados frequentemente precisam de cuidado com `notifyAll`.

**Regra prática:** use um mutex para exclusividade; um semáforo contador para unidades; um semáforo zero para uma ordem simples; mutex + condição para esperar um predicado mutável; monitor quando o estado e as operações devem formar uma abstração única.

## Exercícios de fixação

1. Indique os valores iniciais para uma trava, três conexões disponíveis e um evento ainda não ocorrido.
2. Explique o que `wait(cv, m)` faz com o mutex e por que a condição é verificada em laço.
3. Diferencie `signal`, `broadcast` e o `up` de um semáforo quando ninguém espera.

**Fonte:** Maziero, *Sistemas Operacionais: Conceitos e Mecanismos*, cap. 11, pp. 123–133.

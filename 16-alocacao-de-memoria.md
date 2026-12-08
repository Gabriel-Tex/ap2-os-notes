# Capítulo 16 — Alocação de memória

Memória virtual oferece endereços; ainda é necessário decidir **onde reservar espaço** para páginas, estruturas do núcleo e objetos das aplicações. Um alocador responde a pedidos de tamanhos variáveis e precisa reutilizar blocos devolvidos. O desafio é que a sequência de pedidos altera os espaços livres disponíveis. Este capítulo começa por listas de blocos, mostra fragmentação externa e interna e então explica por que Buddy e Slab resolvem necessidades diferentes. A última etapa é o alocador do heap usado pelos programas.

## 16.1 Alocadores e 16.2 alocação básica

Uma lista básica registra, para cada intervalo, endereço inicial, tamanho e estado livre/ocupado. Ao receber pedido, o alocador encontra intervalo adequado; se for maior, pode dividi-lo em parte entregue e parte ainda livre. Ao receber `free`, marca o intervalo livre e testa vizinhos para **coalescer** áreas contíguas. Os metadados precisam ficar protegidos se várias threads alocam ao mesmo tempo. Seu custo também conta: um pedido de poucos bytes pode exigir cabeçalho, alinhamento e tamanho mínimo de bloco.

O desenho dos blocos afeta a velocidade de busca. Uma única lista percorre muitos elementos; listas separadas por classe de tamanho podem achar blocos mais depressa, mas exigem mais organização. O alocador não consegue prever todas as futuras sequências de `malloc`/`free`, por isso aceita trocas entre rapidez, fragmentação e memória reservada para reutilização.

Um **alocador** recebe pedidos de blocos, encontra espaço livre, registra o bloco em uso e o devolve na liberação. Precisa equilibrar tempo de alocação, aproveitamento da memória e custo dos metadados. Uma implementação básica mantém uma lista de blocos livres/ocupados, divide um bloco livre grande para satisfazer um pedido e junta blocos livres adjacentes na liberação. Alocadores do núcleo gerenciam RAM e objetos internos; alocadores em espaço de usuário gerenciam blocos do heap obtidos do SO.

## 16.3 Fragmentação

**Externa:** memória livre total basta, mas está separada em buracos e nenhum é grande o suficiente para um pedido contíguo. Ex.: buracos de 100 e 200 KiB não atendem pedido contíguo de 250 KiB. **Interna:** bytes reservados dentro de um bloco alocado excedem os bytes pedidos. Ex.: pedido de 70 KiB em bloco de 128 KiB desperdiça 58 KiB internamente. Paginação elimina a necessidade de contiguidade do processo, mas a última página e os blocos arredondados ainda podem desperdiçar espaço interno.

| Estratégia | Escolha do buraco | Observação |
|---|---|---|
| *First fit* | Primeiro que cabe | Busca geralmente rápida; divide o buraco se sobrar espaço. |
| *Next fit* | Primeiro que cabe a partir da posição da última busca | Espalha a busca; resultado depende da posição corrente. |
| *Best fit* | Menor que cabe | Reduz sobra imediata, mas pode criar muitos fragmentos minúsculos. |
| *Worst fit* | Maior disponível | Preserva sobra grande, mas pode desperdiçar blocos grandes. |

**Coalescência** junta buracos adjacentes; **compactação/desfragmentação** move blocos ocupados para reunir o espaço livre, exigindo realocação correta dos endereços e custo de cópia. Arredondar tamanhos pode reduzir buracos externos ao preço de fragmentação interna. Nenhuma estratégia simples é melhor em toda sequência de pedidos.

### Simulação de alocação e fragmentação

Imagine buracos livres de 10, 30 e 20 KiB, nessa ordem, e pedido de 18 KiB. *First fit* escolhe o bloco de 30 e deixa 12; *best fit* escolhe 20 e deixa 2; *worst fit* também escolhe 30 e deixa 12. O resultado imediato não diz qual estratégia será melhor depois: pedidos futuros podem aproveitar ou não as sobras. *Next fit* começa a busca depois da posição da última alocação e, por isso, é preciso guardar essa posição durante toda a simulação. Ao liberar um bloco, verifique se os vizinhos também estão livres; juntá-los reduz a fragmentação externa.

Fragmentação **externa** é espaço livre fora dos blocos alocados, mas quebrado em partes; fragmentação **interna** é espaço dentro do bloco reservado que a aplicação não pediu. Um bloco Buddy de 128 KiB para pedido de 65 KiB deixa 63 KiB internos sem uso. O Buddy encontra rapidamente a classe necessária: arredonda para potência de dois, procura uma classe igual ou maior, divide em metades até o tamanho requerido e registra o par de cada divisão. Na liberação, somente o par correspondente, de mesmo tamanho e livre, pode ser fundido. Uma fusão pode permitir outra no nível superior.

O Slab resolve um problema diferente. Se o núcleo cria e destrói milhares de estruturas iguais, chamar o alocador genérico para cada uma acrescenta custo e metadados. Um cache por tipo mantém objetos prontos para reutilização. A alocação usa primeiro um slab parcialmente ocupado, preservando slabs totalmente vazios para devolução. Isso pode reduzir inicialização repetida, mas manter caches vazios demais também consome RAM; o sistema precisa equilibrar reuso e devolução.

## 16.4 Buddy

**Exemplo guiado:** um bloco livre de 256 KiB precisa atender pedido de 50 KiB. Buddy arredonda para 64 KiB. Divide 256 em dois de 128; divide um desses 128 em dois de 64 e entrega um. Restam um bloco de 64 e outro de 128 livres. Ao liberar o bloco entregue, ele se funde com seu par de 64; o novo bloco de 128 só se funde com o outro de 128 se aquele também estiver livre. O endereço do buddy depende da divisão original; tamanho igual e proximidade visual não bastam.

O alocador **Buddy** usa blocos de tamanhos em potências de dois. Para pedido de 50 KiB, escolhe bloco de 64 KiB. Se não houver, divide recursivamente um bloco maior em dois *buddies* até obter 64 KiB. Na liberação, se o buddy correspondente também estiver livre, funde os dois, repetindo em níveis superiores. A busca, divisão e fusão são rápidas e ajudam a controlar a fragmentação externa. A desvantagem é a fragmentação interna: um pedido pouco acima de uma potência de dois pode ocupar quase o dobro. Só buddies da mesma divisão podem ser fundidos; dois blocos livres adjacentes arbitrários não bastam.

## 16.5 Slab

Slab nasce da observação de que o núcleo aloca os mesmos tipos de objeto repetidamente. Um inode em memória ou descritor de processo tem tamanho e estrutura conhecidos; reservar uma página e subdividi-la em objetos desse tipo reduz busca e fragmentação. O cache classifica slabs em **cheios**, **parciais** e **vazios**. Um slab vazio pode ficar disponível para futura demanda ou ser devolvido ao alocador de páginas. Reusar um objeto não significa conservar dados antigos indevidamente: o alocador/usuário deve reinicializar os campos que precisam de novo valor.

O **Slab** é especializado em objetos de tamanho conhecido do núcleo (descritores de processos, arquivos, sockets). Há um **cache por tipo de objeto**, dividido em *slabs* com vários objetos iguais; slabs podem estar cheios, parciais ou vazios. A alocação prefere objeto livre em slab parcial; se necessário usa slab vazio ou obtém novas páginas do alocador físico. Ao liberar, o objeto volta ao cache e pode ser reutilizado, evitando alocações e inicializações repetidas. Slabs inteiramente vazios podem ser devolvidos ao alocador subjacente. Compare: Buddy fornece blocos físicos de tamanhos variados; Slab fornece objetos de tipo/tamanho específico sobre esses blocos.

## 16.6 Espaço de usuário

Funções como `malloc` e `free` mantêm metadados sobre blocos do heap e pedem mais memória ao SO quando necessário. Podem usar listas de tamanhos, divisão, coalescência e caches para acelerar pedidos. **Coleta de lixo** é outra forma de recuperar objetos dinâmicos: identifica os que não são mais alcançáveis e libera sua memória. Evita parte dos erros de liberação manual e facilita ciclos de vida complexos, mas requer trabalho adicional, pode aumentar uso de memória e causar pausas. Um objeto ainda alcançável, mesmo sem utilidade lógica, não é coletado.

### O que acontece ao pedir memória no programa

Um `malloc` não costuma fazer uma chamada de sistema para cada objeto pequeno. A biblioteca recebe áreas maiores do SO, subdivide-as e mantém suas próprias listas/classes de blocos. `free` devolve um bloco à biblioteca; ele pode continuar no heap do processo para reutilização, sem ser imediatamente devolvido ao SO. Esse desenho explica por que “memória livre dentro do alocador” e “RAM devolvida ao sistema” não são sinônimos.

Na coleta de lixo, o coletor parte de **raízes** (pilhas, registradores e variáveis globais) e percorre referências para identificar objetos alcançáveis. Um objeto inacessível pode ser recuperado mesmo se participar de um ciclo, dependendo do algoritmo usado. A vantagem é evitar liberar manualmente um objeto ainda em uso; a desvantagem inclui trabalho de rastreamento, memória extra e pausas ou custo concorrente. Manter referências desnecessárias causa vazamento lógico, pois o coletor vê o objeto como alcançável.

## Exercícios de fixação

1. Em uma sequência de alocações, desenhe os buracos após cada pedido para *first*, *best* e *worst fit*.
2. Para Buddy, arredonde cada pedido para a próxima potência de dois; mostre cada divisão e só funda buddies livres correspondentes.
3. Diferencie fragmentação externa/interna, Buddy/Slab e liberação manual/coleta de lixo.

**Fontes:** Maziero, *Sistemas Operacionais: Conceitos e Mecanismos*, cap. 16, pp. 194–204; lista de exercícios, prova e segunda chamada da disciplina.

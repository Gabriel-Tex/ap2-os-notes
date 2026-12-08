# Capítulo 15 — Uso da memória

Depois de entender como a MMU traduz endereços, precisamos saber **o que um processo coloca no seu espaço virtual**. Código, dados globais, variáveis locais e objetos dinâmicos têm funções e durações diferentes. Este capítulo relaciona cada um a uma região típica — TEXT, DATA, BSS, HEAP ou STACK — e acompanha o caminho do programa da compilação à execução. Ao estudar o mapa, não confunda endereço virtual, quadro físico, duração da variável e escopo do nome: são propriedades diferentes.

## 15.1 Espaço de endereçamento virtual

Cada processo tem sua própria visão de endereços. Em muitos sistemas, parte dela é reservada às regiões de usuário e parte ao núcleo, com permissões que impedem o processo de acessar diretamente o núcleo. O arranjo exato depende da arquitetura e do SO. A MMU traduz e protege cada acesso; dois processos podem usar o mesmo endereço virtual para dados físicos diferentes.

## 15.2 Regiões de um processo

**Percorra a vida de um programa:** o executável em disco contém instruções e dados iniciais. Ao iniciar, o carregador mapeia a parte de código em TEXT e os valores globais inicializados em DATA. A BSS reserva espaço para globais sem valores gravados no executável e começa zerada. A execução chama funções, empilhando quadros de ativação em STACK; pedidos explícitos como `malloc` crescem/ocupam HEAP. O processo pode ainda mapear bibliotecas e arquivos. Essas regiões são **virtuais**: o SO pode associá-las a quadros físicos não contíguos e materializar páginas somente quando usadas.

O crescimento oposto típico de heap e pilha aproveita uma faixa intermediária do espaço virtual. Ainda assim, pilha tem limite: recursão profunda pode esgotá-la, enquanto muitas alocações dinâmicas podem esgotar heap ou memória disponível. O fato de haver endereço virtual livre não garante que o SO conseguirá fornecer RAM ou armazenamento de apoio quando a página for realmente tocada.

| Região | Conteúdo | Duração/permissões usuais |
|---|---|---|
| **TEXT** | Código executável | Fixa; leitura e execução, normalmente sem escrita. |
| **DATA** | Globais e locais `static` inicializadas | Toda a execução; leitura e escrita. |
| **BSS** | Globais e locais `static` sem inicialização explícita | Toda a execução; inicializada com zero pelo carregador/SO. |
| **HEAP** | Blocos alocados dinamicamente | Variável; dura até liberação ou fim do processo. |
| **STACK** | Chamadas, endereços de retorno, parâmetros e variáveis automáticas | Varia com chamadas; cada thread possui sua pilha. |

Em um layout comum, heap cresce para endereços maiores e pilha para menores, mas isso é convenção, não regra universal. Outras regiões incluem bibliotecas compartilhadas e arquivos mapeados. Permissões diferentes por região ajudam a impedir escrita acidental em código e execução de dados. **ASLR** pode variar endereços entre execuções, dificultando ataques que dependem de posições previsíveis.

### Reconhecendo regiões em um mapa real

Um mapa de memória de processo mostra **intervalos virtuais** com permissões e, às vezes, arquivo de origem. Um trecho `r-x` ligado ao executável costuma conter instruções; `rw-` anônimo pode ser heap, BSS ou outra alocação; uma área rotulada `[stack]` é pilha. A permissão `x` autoriza buscar instruções, `w` autoriza modificar, `r` autoriza ler. Não identifique uma região apenas pela posição: bibliotecas e mapeamentos também ocupam o espaço entre heap e pilha. A soma dos tamanhos virtuais mapeados não é necessariamente o consumo de RAM, pois páginas podem estar ausentes, compartilhadas ou ainda não materializadas.

**Alocação estática** descreve duração, não necessariamente endereço físico fixo. Uma global existe durante toda a execução, mas suas páginas podem mudar de quadro ou nem estar residentes em certos momentos. **Alocação automática** está ligada à entrada/saída de uma função; guardar o endereço de uma variável local e usá-lo depois do retorno é incorreto. **Alocação dinâmica** permite duração independente da pilha, mas exige uma política de liberação. Essa separação evita confundir o lugar lógico de um dado com a forma como o SO o pagina fisicamente.

### Proteção e localização

Marcar TEXT como não gravável impede alterações acidentais de instruções; marcar pilha/heap como não executáveis reduz certas formas de exploração. Áreas podem ser reservadas virtualmente sem ocupar quadros físicos de imediato. Bibliotecas compartilhadas e arquivos mapeados acrescentam regiões ao mapa do processo. A posição dessas regiões pode mudar entre execuções por ASLR, e o desenho exato difere entre arquiteturas de 32/64 bits e sistemas operacionais. Portanto, ao desenhar o layout, apresente **funções e relações** entre regiões, não suponha endereços fixos universais.

## 15.3 Alocação de variáveis

- **Estática:** espaço definido na compilação, reservado do início ao fim do processo; globais e `static` ficam em DATA ou BSS. O valor de uma variável local `static` persiste entre chamadas.
- **Automática:** variáveis locais comuns e parâmetros pertencem à ativação de uma função, normalmente na pilha; são criados a cada chamada e deixam de existir no retorno. Chamadas recursivas têm ativações separadas.
- **Dinâmica:** programa solicita blocos no heap (`malloc`/`free`, por exemplo). A duração independe da função que fez a alocação. Esquecer a liberação causa vazamento; usar depois de liberar causa acesso inválido. Linguagens com coleta de lixo liberam objetos não alcançáveis automaticamente, com custo de tempo, memória e eventual pausa.

**Atenção:** duração de armazenamento, escopo de nome e visibilidade são conceitos distintos. Uma variável `static` local tem escopo local e duração de todo o processo.

## 15.4 Atribuição de endereços (*binding*)

Na **compilação**, um compilador pode produzir endereços relativos ou absolutos se conhece a posição final. Na **ligação/carga**, referências relocáveis são ajustadas quando módulos são combinados ou colocados no espaço do processo. Na **execução**, a tradução pela MMU associa virtual a físico e permite que o SO mude quadros sem reescrever cada instrução do programa. Uma biblioteca compartilhada pode entrar em posição virtual diferente em processos diferentes; símbolos ainda podem resolver corretamente graças às regras de ligação e relocação.

O nome de uma variável precisa ser associado a um endereço. Isso pode ocorrer na **compilação** (endereço fixo se localização conhecida), na **carga/ligação** (código relocável ajustado ao carregar) ou na **execução** (tradução dinâmica pela MMU, permitindo realocação e proteção durante a execução). O compilador e o ligador organizam símbolos e referências; o carregador prepara as regiões; a MMU traduz endereços virtuais durante a execução. Não confunda a resolução de um símbolo no programa com a tradução virtual → físico em cada acesso.

### Da compilação à execução

O compilador transforma nomes como `saldo` em referências a símbolos e deslocamentos. O ligador combina módulos e bibliotecas, resolvendo parte das referências. O carregador cria o espaço virtual do processo, mapeia código e dados e prepara a pilha inicial. Durante a execução, a MMU traduz cada acesso virtual segundo as tabelas do processo. Assim, **atribuir endereço a um símbolo** e **traduzir esse endereço para um quadro físico** são etapas diferentes. Um executável não precisa conter os endereços físicos definitivos da RAM.

Exemplo em C: `int total = 7` global vai a DATA; `int contador` global sem inicialização explícita vai a BSS e começa em zero; o código de `main` vai a TEXT. Dentro de `main`, `int x` comum tem duração da chamada e normalmente usa a pilha; `static int chamadas` conserva seu valor de uma chamada para outra e vai a DATA/BSS. `malloc(100)` reserva um bloco dinâmico no heap e devolve um ponteiro; a variável local que guarda esse ponteiro pode estar na pilha. Quando a função retorna, o ponteiro local desaparece, mas o bloco do heap **não** é liberado automaticamente em C. Se não houver outra referência, ocorre vazamento.

Cada chamada de função cria um **quadro de ativação** com informações necessárias para retornar e, conceitualmente, parâmetros e variáveis locais. Uma chamada recursiva cria outro quadro, por isso chamadas simultâneas não compartilham as mesmas variáveis automáticas. Em programa multithread, as threads compartilham TEXT, DATA, BSS e heap do processo, mas cada uma tem sua pilha. Compartilhar heap não torna as operações sobre seus objetos automaticamente seguras: ainda pode ser necessária sincronização.

## Exercícios de fixação

1. Desenhe TEXT, DATA, BSS, HEAP e STACK e dê um exemplo de conteúdo para cada.
2. Compare alocação estática, automática e dinâmica quanto a local e duração.
3. Explique em que momentos endereços podem ser atribuídos e o papel de compilador, carregador e MMU.

**Fontes:** Maziero, *Sistemas Operacionais: Conceitos e Mecanismos*, cap. 15, pp. 184–193; lista de exercícios e segunda chamada da disciplina.

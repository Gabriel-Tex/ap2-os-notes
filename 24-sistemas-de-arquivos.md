# Capítulo 24 — Sistemas de arquivos

O dispositivo de blocos oferece posições numeradas; aplicações querem arquivos nomeados que cresçam, encolham e sobrevivam a reinícios. O sistema de arquivos faz essa tradução. Para acompanhá-la, imagine um pedido de leitura: o caminho leva ao inode, o inode ou estrutura equivalente leva ao bloco lógico, o alocador aponta ao bloco no volume e o cache decide se é preciso acessar o disco. A mesma organização também precisa registrar blocos livres e manter dados/metadados consistentes caso a máquina desligue durante uma atualização.

## 24.1–24.2 Arquitetura geral

O sistema de arquivos transforma armazenamento bruto em arquivos com nomes, conteúdo e atributos. Caminho típico: **biblioteca/chamada de sistema → VFS → organização/alocação de arquivos → gerência de blocos/cache → driver → controlador → dispositivo**. O **VFS** uniformiza diferentes sistemas de arquivos, resolve diretórios e mantém informações de arquivos abertos; a camada de blocos mapeia pedidos em blocos físicos e usa cache. **Dados** são o conteúdo dos arquivos; **metadados** incluem inodes, diretórios, mapas de espaço livre, permissões e informações do volume. Sua consistência é essencial.

### Do caminho ao bloco físico

Quando uma aplicação pede o byte de um arquivo, o sistema precisa resolver o **nome** até o arquivo, identificar a **posição lógica** dentro dele, encontrar o **bloco lógico** correspondente e mapear esse bloco para um local do volume. A camada de blocos verifica o cache e, em falta, pede ao driver que leia o dispositivo. Essa cadeia explica por que um `read` pode exigir mais de uma leitura física: antes dos dados podem ser necessários diretórios, inode, bloco de índices e metadados. Caches em níveis diferentes podem eliminar algumas dessas leituras.

Particionar delimita regiões do dispositivo; formatar cria um sistema de arquivos dentro de uma delas; montar liga sua raiz a um ponto da árvore global. São operações diferentes. Num volume montado em `/home`, resolver `/home/ana` atravessa o ponto de montagem e passa a consultar os diretórios do outro volume. Desmontar precisa concluir referências e escritas pendentes. Em provas que mencionam MBR, lembre que ele descreve partições do **disco**, enquanto VBR descreve/inicializa um **volume**; GPT é uma alternativa atual ao esquema MBR.

## 24.3 Espaços de armazenamento

Um disco pode ser dividido em **partições**, cada uma com um volume/sistema de arquivos. No esquema legado **MBR**, o primeiro setor do disco contém código inicial de boot e tabela de partições; o **VBR** fica no início de uma partição/volume. Existem outros esquemas, como GPT, portanto MBR/VBR não são universais. **Formatar** cria as estruturas do sistema de arquivos. **Montar** integra a árvore do volume à árvore de nomes do SO (por exemplo, em `/home`); **desmontar/ejetar** conclui operações pendentes e remove essa associação. Retirar mídia antes de descarregar escritas em cache pode perder dados.

## 24.4 Blocos e cache

**Uma leitura com e sem cache:** a primeira leitura de um bloco inexistente em RAM atravessa sistema de arquivos, gerência de blocos, driver e dispositivo. O resultado pode ficar no cache; uma segunda leitura do mesmo bloco volta da RAM. Read-ahead tenta antecipar blocos vizinhos porque ler sequencialmente é comum; se o programa pula aleatoriamente entre posições, essa antecipação pode consumir memória e E/S sem benefício. Na escrita write-through, o processo espera a gravação requerida; na write-back, a página/bloco fica marcado como sujo e será escrito mais tarde. O desempenho melhora, mas uma queda entre aceitar a escrita e persistir os bytes pode perdê-los.

O dispositivo transfere **blocos físicos/setores**; o sistema de arquivos pode agrupar vários em **blocos lógicos ou clusters**. O arquivo usa um número inteiro de clusters: tamanho de 5 KiB com clusters de 4 KiB ocupa 8 KiB de dados alocados e desperdiça 3 KiB no último cluster (**fragmentação interna**).

| Política | Funcionamento | Principal efeito |
|---|---|---|
| **Read-through** | Em erro de cache, lê bloco do disco e o guarda no cache | Próximas leituras podem evitar disco. |
| **Read-ahead** | Antecipa blocos seguintes | Ajuda acesso sequencial; pode gastar E/S em acesso aleatório. |
| **Write-through** | Escreve no disco antes de concluir a operação de cache | Mais segurança imediata, maior latência. |
| **Write-back** | Aceita escrita no cache e grava no disco depois | Melhor desempenho, mas dados sujos podem se perder antes da gravação. |

`close` ou conclusão de `write` com write-back não significam necessariamente persistência física. Sincronizar/desmontar com segurança é importante em mídia removível.

## 24.5 Alocação dos blocos de um arquivo

**Separando posições:** o byte de deslocamento `d` num arquivo com blocos de `B` bytes está no bloco lógico `⌊d/B⌋`, na posição interna `d mod B`. O alocador traduz esse número lógico para um bloco físico do volume. Em alocação contígua, a tradução é soma; em lista encadeada, é percurso; em FAT, percorre-se a tabela; em índice, consulta-se uma entrada. Essa fórmula deve vir **antes** de contar leituras de disco: primeiro descubra qual bloco lógico se deseja, depois identifique quantos metadados precisam ser lidos para achá-lo.

No exemplo de inode com ponteiros diretos e indiretos, os primeiros 12 blocos lógicos usam ponteiros no próprio inode. Os próximos `P` blocos, onde `P = tamanho do bloco / tamanho do ponteiro`, usam o bloco de indireção simples. Depois vêm `P²` blocos alcançados pela indireção dupla e `P³` pela tripla. Para saber o nível de um deslocamento, subtraia as faixas anteriores até o bloco cair em uma faixa. O **tamanho máximo de dados** soma as capacidades dessas quatro faixas e multiplica por `B`; blocos de índice ocupam espaço extra no disco, mas não aumentam os bytes úteis do arquivo.

O **bloco lógico do arquivo** é sua posição dentro do arquivo; o alocador o associa a um **bloco do volume**. Compare as estratégias:

| Estratégia | Como localiza blocos | Acesso aleatório | Crescimento, fragmentação e robustez |
|---|---|---|---|
| **Contígua** | Início físico + deslocamento lógico | Direto e rápido | Precisa área contígua; crescimento difícil e fragmentação externa. Um bloco ruim tende a afetar só seu trecho. |
| **Encadeada simples** | Cada bloco aponta ao próximo | Lento: percorre a cadeia | Cresce com qualquer bloco livre; sem fragmentação externa entre blocos, mas ponteiro corrompido pode perder o restante da cadeia. |
| **FAT** | Cadeia de ponteiros numa tabela separada, muitas vezes em RAM | Percorre entradas na FAT; evita ler cada bloco de dados para seguir a cadeia | Flexível; FAT é metadado crítico e sua corrupção afeta muitos arquivos. |
| **Indexada (inode)** | Índice próprio guarda endereços dos blocos | Consulta ponteiro correspondente | Flexível; blocos de índice custam espaço/E/S e corrupção deles pode afetar partes grandes do arquivo. |

Na **indexação simples**, o inode contém um conjunto limitado de ponteiros. Na **multinível**, ponteiros diretos chegam aos dados; indireto simples aponta para um bloco de ponteiros; duplo aponta para blocos que apontam para blocos de ponteiros; triplo acrescenta outro nível. Isso permite arquivos grandes sem reservar um índice enorme para arquivos pequenos. O exemplo didático do livro usa 12 diretos + 1 simples + 1 duplo + 1 triplo. Sistemas reais podem usar **extents**, que registram `(bloco lógico inicial, bloco físico inicial, comprimento)` para representar uma sequência contígua com poucos metadados; Ext4 frequentemente usa extents em vez da árvore clássica de ponteiros.

**Cálculo de prova:** blocos de 4 KiB e ponteiros de 8 bytes dão `4096/8 = 512` ponteiros por bloco. Com 12 diretos e níveis simples/duplo/triplo, a capacidade teórica de dados é `(12 + 512 + 512² + 512³) × 4096 = 550.831.702.016 bytes ≈ 513 GiB` (desconsiderando outros limites do formato). O byte em deslocamento 10 MiB cai na região duplamente indireta: com inode em memória e nenhum índice/dado em cache, **2 leituras de índice + 1 de dados = 3 acessos**. Um arquivo de 3 MiB usa 768 blocos de dados: 12 diretos, 512 via indireto simples e 244 via duplo; requer **3 blocos de índice** (um simples, um duplo de topo e um de segundo nível). Use sempre os tamanhos e ponteiros dados no enunciado, não os números diferentes do exemplo do livro.

### Comparação trabalhada das alocações

Considere o bloco lógico 50 de um arquivo com 100 blocos e nenhum dado em cache. Na **contígua**, se início físico e tamanho estão no descritor em memória, o bloco físico é `início + 50`: uma leitura do bloco de dados. Na **encadeada simples**, deve-se seguir desde o primeiro bloco até o 50; como os ponteiros ficam nos próprios blocos, são necessárias leituras sequenciais da cadeia até chegar ao alvo (51 leituras se numeramos 0 a 50 e cada bloco precisa ser lido). Na **FAT toda em RAM**, a cadeia de endereços é seguida na tabela em memória e só o bloco de dados precisa ser lido do disco; ainda há trabalho proporcional ao número de elos. Na **indexada simples** com índice em disco, lê-se o bloco de índice e então o de dados: duas leituras. Se o índice já está em cache, sobra uma. Informe sempre onde estão metadados e qual índice foi dado como hipótese.

Na alocação contígua, o acesso aleatório é aritmético, mas aumentar arquivo pode exigir movê-lo se o bloco seguinte está ocupado. Na encadeada, qualquer bloco livre serve, porém a perda de um ponteiro pode tornar inacessível todo o restante. FAT move os ponteiros para uma tabela central, o que melhora a navegação se ela está em cache, mas torna essa tabela um ponto crítico. A indexação por inode isola o mapa de cada arquivo e permite chegar a blocos distantes sem percorrer todos os anteriores; acessos indiretos pagam por mais níveis de índice. Extents compactam a descrição de sequências contíguas, mas arquivos muito fragmentados exigem mais extents.

## 24.6 Gestão de espaço livre

Um bitmap de blocos só é correto se concordar com os ponteiros dos arquivos. Se marca como livre um bloco ainda referenciado, o alocador pode entregá-lo a outro arquivo. Se marca como ocupado um bloco sem referência, o espaço fica perdido. Uma lista de blocos livres pode economizar busca em certas condições, mas precisa manter ponteiros íntegros; uma lista de intervalos registra início e comprimento de regiões contíguas e é compacta quando há grandes áreas livres. Para criar um arquivo, o sistema também precisa encontrar um inode/descritor livre, daí o segundo mapa de ocupação.

O SO precisa registrar quais blocos podem ser alocados. **Bitmap:** um bit por bloco, compacto e fácil de consultar por sequências livres. Para volume de 1 TiB em blocos de 4 KiB: `2^40 / 2^12 = 2^28` blocos; `2^28 / 8 = 2^25` bytes = **32 MiB** de bitmap. Outras opções são lista encadeada de blocos livres e lista de grupos/intervalos contíguos. Também é preciso controlar **inodes livres**, frequentemente por outro bitmap. Bits, ponteiros e blocos devem ser atualizados de modo consistente.

### Consistência após falhas (tema da lista)

Remover um arquivo envolve retirar entrada de diretório, atualizar referência/inode e devolver blocos ao conjunto livre. Se houver queda entre etapas, podem ficar **inodes/blocos órfãos** (espaço perdido) ou **blocos marcados livres ainda referenciados** (risco de sobreposição e corrupção). `fsck` percorre metadados para detectar e reparar inconsistências, mas pode demorar num volume grande. **Journaling** registra mudanças de metadados antes de aplicá-las para permitir replay/rollback consistente após queda; **copy-on-write** grava novas versões e só depois troca referências de forma controlada. Ambos protegem a consistência estrutural conforme sua implementação; não garantem automaticamente que todo dado recém-escrito sobreviva a uma falha.

### Garantir consistência em várias estruturas

Criar ou remover um arquivo não modifica apenas seus dados. Também muda entrada de diretório, inode, contador de links, mapa de blocos e possivelmente mapa de inodes. Se houver queda depois de apenas parte das alterações, as estruturas divergem. Por exemplo, um bloco marcado livre mas ainda referenciado pode ser entregue a outro arquivo, causando corrupção; um bloco ocupado sem referência causa vazamento de espaço. `fsck` examina relações entre estruturas para reconstruir consistência, podendo exigir longa varredura. Journal registra a intenção/alterações para recuperação após queda; copy-on-write grava nova árvore de metadados e só então publica sua raiz. A ordem de gravação e as garantias de durabilidade importam: consistência dos metadados não é automaticamente garantia de todos os bytes novos do usuário.

## Exercícios de fixação

1. Compare contígua, encadeada, FAT e indexada em acesso aleatório, crescimento e efeito de corrupção.
2. Conte blocos de índice e leituras para deslocamentos, verificando primeiro quantos ponteiros cabem em um bloco.
3. Calcule bitmap e desperdício no último cluster com unidades consistentes.
4. Explique cache de leitura/escrita e por que ejetar mídia com segurança.

**Fontes:** Maziero, *Sistemas Operacionais: Conceitos e Mecanismos*, cap. 24, pp. 301–323; lista de exercícios da disciplina, questões 86–96 e 98.

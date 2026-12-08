# Capítulo 22 — O conceito de arquivo

Um arquivo parece simples para o usuário — um nome que abre um documento —, mas envolve várias abstrações. Seu **conteúdo** é diferente dos **metadados** que descrevem tamanho, dono e permissões; seu **nome** é diferente de sua identidade no sistema de arquivos; seu **formato** é definido pela aplicação ou por convenções, não apenas pela extensão. Este capítulo constrói essas distinções antes de mostrar formatos comuns e arquivos especiais. Elas serão necessárias para entender descritores, inodes, diretórios e links nos capítulos seguintes.

## 22.1 Elementos básicos

Um **arquivo** é uma unidade nomeada de armazenamento persistente: em geral, o SO oferece uma sequência de bytes que pode ser guardada e recuperada depois que o computador desliga. Diretórios organizam nomes em uma hierarquia; o **sistema de arquivos** define como arquivos, diretórios, dados e metadados são representados num volume. Um disco pode conter várias partições/volumes, cada qual com seu sistema de arquivos. Nome, conteúdo, metadados e posição física são conceitos distintos: o mesmo conteúdo pode ser alcançado por mais de um nome e seus blocos não precisam ser contíguos.

### O arquivo visto por usuário, aplicação e sistema

Para o usuário, nome e diretório são a forma de encontrar um documento. Para a aplicação, o arquivo é uma sequência de bytes ou registros e operações de leitura/escrita. Para o sistema de arquivos, é um conjunto de metadados e blocos alocados em um volume. Essas visões se relacionam, mas não são idênticas: renomear um arquivo muda sua entrada de diretório sem reescrever necessariamente seus dados; abrir um arquivo cria uma referência temporária em memória, não outra cópia do conteúdo.

O **tamanho lógico** é a quantidade de bytes do conteúdo. O espaço físico ocupado pode ser maior por causa de blocos/clusters inteiros e metadados, ou menor em arquivos esparsos e compressão. Datas também têm significados diferentes: última leitura, última modificação de conteúdo e última mudança de metadados não precisam coincidir. Permissões e proprietário controlam quem pode executar operações; a localização física não é algo que a aplicação normalmente precise conhecer.

## 22.2 Atributos e operações

**Atributos** usuais: nome, tipo, tamanho, proprietário, permissões, localização e datas de criação, acesso e modificação. O conjunto exato depende do sistema de arquivos. **Operações** básicas: criar, abrir, ler, escrever, fechar, remover e alterar atributos. Abrir localiza o arquivo, verifica o acesso pedido e cria uma referência na memória do processo; ler/escrever usam essa referência. Copiar normalmente envolve criar outro arquivo e transferir dados; renomear e truncar podem ter operações próprias.

**Exemplo de ciclo de vida:** ao criar `notas.txt`, o sistema registra o nome num diretório, cria metadados com tamanho zero e define dono/permissões. Ao abrir para escrita, verifica se o usuário pode escrever e devolve um descritor. Uma escrita de 5000 bytes aumenta o tamanho lógico e pode alocar dois clusters de 4 KiB, além de atualizar a data de modificação. Ao fechar, a referência da aplicação termina, mas os dados podem ainda depender de cache até serem efetivamente persistidos. Ao renomear, o conteúdo pode permanecer nos mesmos blocos; ao remover, o nome desaparece e o espaço será recuperado quando não houver referências remanescentes.

O formato do conteúdo não determina as permissões: um JPEG pode ser legível ou privado; um executável pode não ter permissão de execução. Também é possível ter dois arquivos com mesmo tamanho e formato em posições diferentes.

### Como operações alteram nome, metadados e conteúdo

Ler não deve alterar o conteúdo, mas pode atualizar a data de acesso, conforme política do sistema. Remover um nome não significa apagar imediatamente cada byte físico: o arquivo pode continuar aberto ou ter outro nome por meio de hard link. É necessário atualizar referências e só depois liberar seus blocos.

Os diretórios também são objetos do sistema de arquivos. Eles relacionam nomes a identificadores de arquivos, e podem conter outros diretórios, formando uma árvore. Um **volume** é uma unidade lógica de armazenamento que pode conter um sistema de arquivos; montar o volume torna essa árvore acessível por um ponto da hierarquia do SO. Isso conecta o conceito abstrato de arquivo aos mecanismos detalhados nos capítulos 24 e 25.

O diretório e o volume fazem a ponte entre esses metadados e o armazenamento persistente. O primeiro organiza nomes; o segundo fornece o espaço em que o sistema de arquivos mantém blocos de dados e estruturas de controle.

## 22.3 Formatos de arquivos

| Forma | Organização | Exemplo / ponto de atenção |
|---|---|---|
| Sequência de bytes | O núcleo pouco interpreta o conteúdo; a aplicação conhece a estrutura | Modelo comum em UNIX. |
| Registros | Itens estruturados em sequência ou por índice/chave | Pode ser suporte do SO ou biblioteca/banco de dados. |
| Texto | Caracteres em linhas, com codificação e convenção de fim de linha | UNIX usa LF (`\n`); Windows costuma usar CR+LF (`\r\n`). O CR pode aparecer como `^M` num editor que não o trate. |
| Código | Cabeçalhos e seções para carregar/ligar programas | ELF em sistemas UNIX; PE no Windows. |

Em **sequência de bytes**, posições são contadas desde o começo do arquivo. Se uma aplicação quer registros, precisa definir onde cada registro começa e termina; registros de tamanho fixo permitem achar o registro n por aritmética, enquanto registros variáveis exigem delimitadores ou um índice. Em **arquivo indexado**, uma estrutura liga chave à posição do registro e acelera buscas, mas precisa ser atualizada sempre que registros mudam. O SO pode oferecer essa estrutura ou a aplicação/banco de dados pode construí-la sobre arquivo comum.

Um executável tem formato que o carregador entende: cabeçalho identifica arquitetura e seções, e as seções indicam código, dados e outras informações necessárias para carregar/ligar o programa. Identificar bytes iniciais como ELF não é o mesmo que executar o arquivo: ainda são necessárias arquitetura compatível, conteúdo válido e permissão de execução. Esse detalhe conecta a identificação por magic number à organização de memória estudada no capítulo 15.

O **tipo** pode ser sugerido pela extensão (`.jpg`), por metadado/MIME (`text/plain`) ou por **número mágico**: bytes convencionados no início do conteúdo, como `0x7F` seguido de `ELF`. Extensão pode estar errada e não prova o formato. Magic number identifica um padrão de conteúdo, não o local no disco nem permissões. Texto ainda depende da **codificação** dos caracteres (por exemplo, UTF-8), que é questão diferente do terminador de linha.

### Reconhecendo formatos na prática

Renomear `foto.jpg` para `foto.txt` não converte pixels em texto. Nenhum identificador de tipo, isoladamente, valida completamente um arquivo: um cabeçalho ELF correto pode preceder dados corrompidos. Uma aplicação precisa analisar a estrutura inteira relevante antes de confiar no conteúdo.

Texto puro ainda precisa de uma codificação que mapeie bytes em caracteres. UTF-8, por exemplo, define essa relação; LF e CR+LF definem **separadores de linhas**. O `^M` observado na lista de exercícios é o CR de uma linha Windows quando um programa mostra os bytes sem normalizar a convenção. ELF/PE são arquivos de código com cabeçalho e seções: o carregador usa essas estruturas para mapear código e dados, não trata o executável como uma única sequência indiferenciada.

## 22.4 Arquivos especiais

A interface de arquivo também representa recursos que não são arquivos de dados persistentes: dispositivos em `/dev`, informações do núcleo em `/proc` e `/sys`, pipes e, em certas interfaces, canais de comunicação. Isso reaproveita operações como abrir, ler e escrever, mas a semântica depende do recurso: ler um dispositivo pode consumir dados em tempo real; ler um arquivo comum recupera bytes armazenados.

Ler `/proc` pode gerar informação atual do núcleo, e escrever em um dispositivo pode enviar comando ao hardware. A aplicação deve conhecer as regras do recurso; a existência de um nome de arquivo não implica persistência em disco.

## Exercícios de fixação

1. Separe dados de metadados e cite atributos e operações.
2. Explique por que `^M` aparece ao abrir texto Windows em um editor UNIX simples.
3. Distinga extensão, magic number e tipo MIME; reconheça ELF/PE.

**Fontes:** Maziero, *Sistemas Operacionais: Conceitos e Mecanismos*, cap. 22, pp. 278–287; lista de exercícios da disciplina, questões 81–82.

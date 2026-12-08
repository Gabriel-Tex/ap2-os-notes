# Capítulo 25 — Diretórios e atalhos

Um arquivo pode existir no disco sem que seu conteúdo traga o próprio nome. Diretórios fornecem a associação entre nomes e identificadores de arquivos; caminhos encadeiam buscas por vários diretórios. Links criam nomes alternativos, mas hard links e symlinks guardam informações diferentes e reagem de modo diferente quando um nome desaparece. Neste capítulo, acompanhe sempre o percurso da busca: de qual diretório ela parte, que entrada é consultada, qual inode é encontrado e se algum symlink exige começar outra resolução.

## 25.1 Diretórios

Um **diretório** associa nomes a arquivos, subdiretórios e links; ele não contém fisicamente os bytes de todos esses arquivos. A organização usual é hierárquica, com uma **raiz** e subdiretórios. Um processo tem **diretório de trabalho** (corrente), usado para interpretar caminhos relativos; normalmente o herda do processo pai e pode mudá-lo com `chdir`. Em UNIX, `.` refere-se ao próprio diretório e `..` ao pai (na raiz, permanece na raiz). Diretórios também têm atributos e permissões.

## 25.2 Caminhos de acesso

Um **caminho absoluto** começa na raiz, como `/home/ana/docs/notas.txt`, e independe do diretório corrente. Um **relativo**, como `docs/notas.txt` ou `../docs/notas.txt`, começa no diretório corrente. O separador e as regras de nomes variam por SO. Para alcançar um arquivo, o núcleo percorre cada componente: busca nome no diretório atual, verifica permissões e encontra a referência ao próximo componente. Um mesmo arquivo pode ter mais de um caminho por links; o caminho não é a identidade física do arquivo.

## 25.3 Implementação de diretórios

Um diretório pequeno pode ser percorrido linearmente: compare o nome procurado com cada entrada até achar o identificador correspondente. Em diretório com milhares de nomes, índice ou hash reduz o número de blocos consultados. A entrada geralmente contém pelo menos nome e referência ao objeto; atributos mais detalhados ficam no inode ou estrutura equivalente. Essa separação explica por que dois nomes podem referenciar o mesmo arquivo e por que mover um arquivo dentro do mesmo volume pode alterar diretórios sem copiar seus blocos de dados.

Um diretório é implementado como estrutura de entradas **nome → identificador do arquivo**, como o número de inode em sistemas UNIX. O inode guarda metadados e localização dos blocos; o nome fica na entrada de diretório. A busca pode usar lista ou índice/hash/árvore para diretórios grandes. Entradas `.` e `..` ajudam a navegar na hierarquia. Remover/renomear uma entrada altera nomes e referências, não necessariamente os dados naquele instante.

## 25.4–25.5 Atalhos: link físico e simbólico

**Criação e remoção passo a passo:** comece com `/a/original` apontando ao inode 42, contador 1. Crie hard link `/b/copia` para o mesmo inode: as duas entradas apontam a 42 e o contador vira 2. Crie symlink `/b/atalho` contendo o texto `/a/original`: ele possui outro inode e não muda o contador do inode 42. Remova `/a/original`: o contador de 42 cai a 1, `/b/copia` ainda funciona e `/b/atalho` passa a referenciar caminho inexistente. O conteúdo só será recuperado depois que a última referência apropriada a 42 desaparecer. Esse exercício deve ser resolvido desenhando **entradas → inodes**, não imaginando que hard link é uma cópia dos bytes.

| Aspecto | **Hard link** (atalho físico) | **Symlink** (atalho simbólico) |
|---|---|---|
| O que a entrada guarda | Mesmo número de inode do arquivo original | Caminho de destino armazenado num arquivo de link. |
| Identidade | Dois nomes do **mesmo inode** | Link tem inode próprio; resolução segue o caminho de destino. |
| Outro sistema de arquivos | Não, inode só tem sentido no próprio sistema de arquivos | Sim, se o caminho apontar para lá. |
| Alvo removido/renomeado | Outro hard link continua funcionando; inode/dados persistem enquanto houver referências apropriadas | Pode ficar quebrado, pois guarda o nome antigo. |
| Diretórios | Em geral proibido para usuários, para evitar ciclos | Pode apontar para diretórios. |

O **contador de links** do inode registra quantas entradas de diretório apontam diretamente a ele. Se `notas.txt` tem um nome e ganha `n.txt` como hard link, o contador passa de 1 a 2; criar `s.txt` como symlink não o altera. Remover `notas.txt` reduz o contador para 1: `n.txt` ainda abre o conteúdo; `s.txt`, se apontava ao caminho removido, fica quebrado. Dados só são liberados quando não restam links e não há referências abertas relevantes, conforme a implementação.

### Vida útil de nomes, inodes e dados

Em UNIX, duas entradas `a` e `b` podem conter o mesmo número de inode. Remover `a` elimina apenas aquela entrada e decrementa o contador de links; `b` continua válido. O conteúdo é recuperável enquanto a referência remanescente existir. Um symlink `s → a` contém um **caminho**, então remover `a` quebra `s`, mesmo se `b` ainda aponta ao mesmo inode; o symlink não “sabe” que `b` é outro nome do alvo. Se depois alguém criar um novo arquivo chamado `a`, `s` pode passar a apontar para esse novo objeto. Isso mostra que symlink segue nome, enquanto hard link compartilha identidade de inode.

Hard links não atravessam volumes porque números de inode são interpretados dentro de um único sistema de arquivos. Symlinks podem apontar para caminho em outro volume montado. Hard links para diretórios comuns são restringidos porque múltiplos pais e ciclos complicariam percorrer a árvore e liberar espaço. As entradas `.` e `..` são exceções estruturais geridas pelo sistema.

## 25.6 Tradução de caminhos

Se o cache de nomes já conhece `/home/ana`, a resolução de `/home/ana/docs/notas.txt` pode começar do inode de Ana e buscar apenas `docs` e `notas.txt`. Se nada está em cache, percorre desde a raiz. Um symlink encontrado no meio do caminho acrescenta outra sequência de componentes, e o SO deve verificar permissões ao longo do caminho resultante. Uma entrada de diretório que aponta a inode inexistente é inconsistência; uma entrada de symlink cujo texto aponta a nome ausente é um **link quebrado**, situação permitida. A diferença é importante ao diagnosticar sistemas de arquivos.

Para abrir `/home/ana/docs/notas.txt`, o núcleo parte do inode da raiz, verifica permissão de **busca** (`x`) em `/`, procura `home`, carrega seu inode, repete para `ana` e `docs`, e finalmente encontra o inode de `notas.txt`; depois verifica a permissão requerida no arquivo. Ler (`r`) um diretório permite listar nomes, mas atravessar/buscar um nome exige `x`. Se uma entrada for symlink, lê seu destino e reinicia/continua a resolução conforme o caminho seja absoluto ou relativo. Um hard link exige apenas a busca normal, pois aponta diretamente ao inode.

A **cache de nomes/dentries** guarda associações de componentes/caminhos a inodes e evita leituras repetidas dos blocos de diretório. A **cache de inodes** evita reler metadados; a **cache de dados** evita reler conteúdo. São caches distintos. Para contar E/S em um exercício sem cache, conte separadamente leitura do inode de cada diretório necessário e do seu bloco de entradas, além do inode final. Exemplo, se cada diretório ocupa um bloco, cada inode exige uma leitura e a localização da raiz já é conhecida: `/home/ana/docs/notas.txt` requer **4 blocos de diretório + 5 inodes = 9 leituras** para obter o inode final. O total muda se raiz/inodes/tabelas estiverem em cache, se inodes dividirem um bloco ou se o enunciado contar metadados adicionais.

### Resolução de caminho passo a passo

Tome `/home/ana/docs/notas.txt`. A raiz `/` tem um inode conhecido pelo sistema de arquivos; seu bloco de diretório contém uma entrada `home → inode H`. O núcleo carrega H, verifica se é diretório e se o processo pode atravessá-lo, lê sua entrada `ana → inode A`, e repete até `notas.txt → inode F`. O nome final está no diretório `docs`; F contém metadados e endereços dos blocos do arquivo, mas não precisa conter seu nome. Se uma das pastas do caminho não permite busca, a resolução falha antes de chegar ao arquivo, mesmo que F seja legível.

No caminho relativo `docs/notas.txt`, o ponto de partida é o diretório corrente do processo. `../notas.txt` sobe ao pai e procura ali. Um caminho absoluto em symlink reinicia a resolução a partir da raiz; um destino relativo é interpretado em relação ao diretório **onde está o symlink**, não ao diretório corrente de quem o abriu. Correntes de symlinks exigem novas resoluções e o SO impõe limites para evitar ciclos infinitos. Um hard link não adiciona essa etapa: a entrada já fornece o inode final.

### Cache e contagem de leituras

A cache de nomes guarda resultado de resolução (nome/componente → inode); a cache de inodes guarda metadados; a cache de páginas/blocos guarda conteúdo. Quando tudo está frio, uma busca profunda pode precisar alternar leitura de inode e bloco de diretório várias vezes. Quando está quente, essas etapas podem ocorrer inteiramente em RAM. Em exercícios de E/S, diga se o inode da raiz está disponível, se inodes compartilham bloco e se cada diretório cabe em um bloco. Sem essas hipóteses, uma contagem numérica única pode não ser justificável.

## Exercícios de fixação

1. Resolva caminhos absolutos e relativos com `.`/`..`, verificando permissões em cada diretório.
2. Diferencie hard link e symlink por inode, contador de links, travessia de volumes e comportamento após remoção do nome original.
3. Conte E/S de resolução de caminhos explicitando o que está em cache e o que cada leitura traz.

**Fontes:** Maziero, *Sistemas Operacionais: Conceitos e Mecanismos*, cap. 25, pp. 324–334; lista de exercícios da disciplina, questões 88–89 e 97.

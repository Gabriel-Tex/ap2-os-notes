# Capítulo 18 — Tópicos em gestão de memória

A tabela de páginas não serve apenas para isolar processos. Ela também pode fazer duas tabelas apontarem ao mesmo quadro, dar permissões diferentes a esse quadro e trocar o quadro apontado quando ocorre uma escrita. Dessas possibilidades surgem compartilhamento, cópia sob escrita e arquivo mapeado em memória. Para entender os três, acompanhe uma pergunta por vez: **quais processos apontam ao quadro agora?**; **o que uma leitura vê?**; **o que acontece na primeira escrita?**; **de onde vêm os dados e quando são persistidos?**

## 18.1 Compartilhamento de memória

Considere três processos usando a mesma biblioteca. Sem compartilhamento, cada um guardaria na RAM uma cópia idêntica das páginas de código; com tabelas de páginas, todos podem apontar para os mesmos quadros de código marcados como leitura/execução. Cada processo mantém seu próprio espaço virtual e seus dados privados. O SO precisa controlar quantas referências existem aos quadros: encerrar um processo não pode liberar uma página de código ainda usada pelos outros. A economia cresce com o número de instâncias do mesmo programa ou biblioteca.

Para comunicação por memória compartilhada, o quadro é gravável pelos participantes. Se P1 grava um valor e P2 o lê, ainda é necessário definir **quando** P2 pode ler e como evitar que veja atualização parcial. Semáforo ou mutex coordena o acesso; a memória apenas oferece o meio rápido de troca. Esse princípio liga o capítulo aos problemas de produtores/consumidores: um buffer compartilhado continua precisando de protocolo de coordenação.

Processos isolados podem mapear os **mesmos quadros físicos** em endereços virtuais próprios. Páginas de código de uma biblioteca ou programa, normalmente somente leitura, podem ser compartilhadas por muitos processos e economizar RAM. Uma área compartilhada com permissão de escrita também permite comunicação entre processos, mas exige mutexes/semáforos ou outro mecanismo para evitar condições de disputa. Compartilhar página física não obriga usar o mesmo endereço virtual em todos os processos.

### A mesma página vista de vários processos

Compartilhar memória significa criar entradas em **tabelas de páginas diferentes** que apontam para o **mesmo quadro físico**. Os endereços virtuais podem diferir. Isso é seguro para código somente leitura, desde que as instruções não dependam de estado modificável na própria página. Para dados compartilhados e graváveis, os processos enxergam alterações no mesmo quadro, mas precisam coordenar a ordem das operações: memória compartilhada é meio de comunicação, não protocolo de sincronização.

O COW começa com a mesma economia, mas sua intenção é manter **visões privadas** se houver escrita. A proteção contra escrita é deliberada. Na primeira tentativa de modificar, o núcleo verifica a marca COW, copia a página e muda apenas o mapeamento do escritor. O processo que não escreveu continua no quadro original. Uma página pode continuar compartilhada indefinidamente se ninguém a modificar. Isso torna `fork()` barato quando o filho logo faz `exec()`, pois o trabalho de copiar páginas que seriam descartadas é evitado.

No arquivo mapeado, a origem dos bytes é um arquivo. O mapeamento reserva uma região virtual e as páginas são buscadas **sob demanda**. Com `MAP_SHARED` ou equivalente, uma alteração pode ser propagada ao arquivo; com mapeamento privado, a escrita afeta uma cópia do processo. O fato de a escrita ser visível em RAM não significa que já esteja durável no dispositivo: cache e sincronização ainda importam. Esse mecanismo pode evitar chamadas explícitas de `read`/`write` para cada trecho, mas não dispensa tratar erros de E/S e limites do mapeamento.

## 18.2 *Copy-on-write* (COW)

COW adia uma cópia até que alguém tente modificar os dados. No `fork()`, pai e filho podem apontar para as mesmas páginas físicas, marcadas como somente leitura e COW. Leitura funciona sem copiar. Na primeira escrita, a MMU gera exceção; o núcleo reconhece COW, aloca outro quadro, copia o conteúdo, altera o mapeamento do processo que escreveu e permite a escrita. O outro processo continua vendo a página original. A exceção de COW é uma falta tratável causada por proteção intencional, diferente de escrita ilegal em página realmente somente leitura. A economia é maior quando muitas páginas nunca são modificadas, como ocorre se o filho logo executa outro programa.

## 18.3 Mapeamento de arquivo em memória

**Exemplo:** uma aplicação mapeia um arquivo de 100 MiB, mas consulta apenas a primeira página e uma página perto do fim. O SO pode carregar só essas páginas, não 100 MiB de uma vez. A região virtual reserva endereços para todo o arquivo; as páginas físicas aparecem conforme o acesso. A aplicação usa ponteiros para ler bytes; o sistema de páginas e cache trabalha por trás. Se outro processo mapeia o mesmo arquivo, ambos podem aproveitar páginas físicas de cache, mas a visibilidade de escritas depende de mapeamento compartilhado ou privado e das regras de sincronização.

O SO associa uma região virtual a bytes de um arquivo. O programa acessa esses bytes com leituras/escritas de memória; **não precisa carregar o arquivo inteiro de uma vez**. No primeiro acesso a uma página não residente, o núcleo carrega a parte correspondente do arquivo e atualiza a tabela. Páginas limpas podem ser descartadas e relidas; páginas modificadas exigem tratamento conforme o modo de mapeamento.

- **Compartilhado:** alterações feitas na região podem ser propagadas ao arquivo e vistas por outros processos que o mapeiam, conforme as regras de sincronização do SO.
- **Privado:** alterações usam COW e não modificam o arquivo original.

Mapeamento facilita acesso aleatório e aproveita o cache de páginas do SO. A proteção e os limites do arquivo continuam importantes: acessar fora de uma região válida pode causar exceção. Arquivos executáveis e bibliotecas também podem ser carregados por mapeamento.

### Um cenário que reúne os mecanismos

Suponha dois processos executando o mesmo programa. Suas páginas de **código** podem apontar ao mesmo quadro físico, pois são somente leitura. Seus dados privados normalmente apontam a quadros diferentes. Se um processo foi criado por `fork`, alguns dados podem inicialmente apontar ao mesmo quadro com COW; uma escrita cria uma cópia só para o escritor. Se ambos mapeiam o mesmo arquivo em modo compartilhado, podem novamente apontar a quadros comuns e observar alterações. O tipo de compartilhamento depende da **política do mapeamento**, não apenas de haver um quadro comum no instante inicial.

O fluxo de uma falta também depende da política. Em COW, a página já está na RAM e a falta é provocada para criar uma cópia privada; não é necessário lê-la do disco. Em mapeamento de arquivo ainda não residente, a falta precisa buscar o trecho correspondente do arquivo, a menos que ele já esteja no cache. Em área compartilhada gravável, a escrita normalmente ocorre sobre o quadro comum sem cópia COW. Essa distinção ajuda a interpretar faltas de página sem concluir que toda falta envolve disco.

Ao liberar um mapeamento, o núcleo remove as entradas daquele processo, mas só pode recuperar o quadro físico quando não houver outras referências relevantes. Em compartilhamento de arquivos, uma alteração suja pode permanecer no cache e precisar de sincronização para chegar ao armazenamento persistente. O capítulo combina, portanto, **economia de RAM**, **proteção por página** e **uso do cache**.

## Compare os três mecanismos

| Mecanismo | O que é compartilhado | Quando há cópia ou E/S |
|---|---|---|
| Páginas compartilhadas | Mesmo quadro físico entre processos | Não há cópia por leitura; escrita compartilhada altera estado comum. |
| COW | Quadro físico inicialmente comum | Copia a página na primeira escrita. |
| Arquivo mapeado | Região virtual ligada a arquivo | Carrega páginas sob demanda; escrita pode ir ao arquivo ou a cópia privada. |

## Exercícios de fixação

1. Desenhe duas tabelas de páginas que apontam para o mesmo quadro e identifique se a página é somente leitura, compartilhada gravável ou COW.
2. Simule uma escrita do filho após `fork`: marque a exceção, a cópia do quadro e as duas entradas de tabela resultantes.
3. Compare mapeamento compartilhado e privado de arquivo quanto à visibilidade das alterações e à persistência no disco.

**Fonte:** Maziero, *Sistemas Operacionais: Conceitos e Mecanismos*, cap. 18, pp. 226–232.

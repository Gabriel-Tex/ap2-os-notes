# Capítulo 23 — Uso de arquivos

Depois de definir o que é arquivo, a próxima pergunta é como um processo o usa. A abertura transforma um caminho em uma referência operacional; leituras e escritas usam essa referência e uma posição corrente. Quando vários processos acessam o mesmo arquivo, entram duas questões diferentes: **coordenação** para evitar conflitos e **visibilidade** das alterações. Permissões respondem a uma terceira pergunta: quem pode abrir ou modificar o arquivo? Este capítulo mantém essas três perguntas separadas e as relaciona por exemplos.

## 23.1–23.2 Interface e descritores

**Quem guarda a posição?** O descritor é um identificador usado pelo processo, enquanto o núcleo mantém uma estrutura de arquivo aberto com posição e modo. A biblioteca C pode manter ainda um buffer em `FILE *`. Por isso, `fread` pode obter bytes da memória da biblioteca sem uma chamada de sistema para cada caractere. É importante não misturar acesso por `FILE *` e pelo `fd` subjacente sem sincronizar buffers/posições, pois as duas camadas podem ter visões temporariamente diferentes.

Uma abertura verifica o caminho e o modo pedido. `open` para leitura não autoriza automaticamente escrita; `open` com criação pode gerar arquivo novo; com truncamento pode reduzir a zero um arquivo existente. A posição inicial e a regra de anexação dependem das flags. Quando duas tarefas compartilham uma descrição de arquivo aberto, a posição pode ser compartilhada entre elas; se abrem o mesmo caminho separadamente, geralmente possuem posições próprias. A identidade do arquivo no disco e o estado de uma **abertura específica** são coisas distintas.

Aplicações acessam arquivos por chamadas do núcleo (`open`, `read`, `write`, `close`, `lseek`, `unlink`) ou por bibliotecas (`fopen`, `fread`, `fwrite`, `fclose`). No POSIX, o **descritor de baixo nível** é um inteiro (`fd`) que referencia uma entrada de arquivo aberto; na biblioteca C, `FILE *` é um objeto de alto nível com sua própria estrutura e possível buffer. Abrir resolve o caminho, verifica permissões, prepara estruturas internas e devolve um descritor; falha se o nome, modo ou permissão não permitirem. O arquivo aberto tem um modo e uma posição corrente; fechar libera a referência e permite concluir trabalho pendente. Não confunda `FILE *` com o número do inode nem com o próprio conteúdo do arquivo.

### Da abertura ao fechamento, passo a passo

Ao abrir um caminho, o SO percorre diretórios, verifica permissões e cria uma estrutura de arquivo aberto com modo e posição. O descritor inteiro do processo referencia essa estrutura; a biblioteca pode envolver o descritor em `FILE *` e adicionar buffer. Depois de ler 100 bytes, a posição normalmente avança 100; um `lseek` pode mudá-la para acesso aleatório. Ler no fim do arquivo retorna zero bytes em POSIX, enquanto uma falha retorna erro. Uma chamada pode retornar menos bytes que o pedido, portanto programas robustos verificam a quantidade. Fechar libera a referência do processo; dados em buffers de biblioteca e do núcleo têm regras próprias de descarregamento.

Os modos de abertura fazem diferença: leitura, escrita, criação, truncamento e anexação não são sinônimos. Abrir para anexar posiciona cada escrita no fim segundo a semântica da interface; abrir com truncamento pode descartar o conteúdo anterior. Em acesso mapeado, a aplicação usa endereços de memória e faltas de página trazem regiões sob demanda; em acesso indexado, um índice adicional evita varrer registros até encontrar a chave.

## 23.3 Formas de acesso

- **Sequencial:** operações seguem uma posição corrente, que avança após leitura/escrita. É apropriado para percorrer o arquivo em ordem.
- **Aleatório/direto:** reposiciona-se a posição (por exemplo, com `lseek`) antes do acesso a uma região específica; não requer ler todos os bytes anteriores.
- **Mapeado em memória:** associa bytes do arquivo a endereços virtuais; páginas são carregadas sob demanda e acessadas como memória.
- **Indexado:** uma estrutura de índices associa chaves a registros, acelerando buscas por chave; pode ser fornecida pelo SO ou por software sobre arquivos comuns.

## 23.4 Compartilhamento, travas e semântica

**Exemplo de sessão:** P1 e P2 abrem um arquivo com valor 10. P1 escreve 20 e lê 20 em sua sessão. Sob semântica de sessão, P2, que abriu antes de P1 fechar, pode continuar vendo 10. Quando P1 fecha, P3 abre e vê 20. Assim, “P1 escreveu antes de P2 ler” não basta para determinar o resultado; é preciso considerar quando cada sessão começou e terminou. Sob semântica UNIX, a leitura posterior de P2 tenderia a observar o valor atualizado conforme as regras do sistema.

Travas resolvem conflito de operações, mas não substituem uma política de persistência. Mesmo com trava exclusiva, um processo pode concluir a escrita em cache e o disco ainda não ter recebido os bytes. Para projetar uma atualização segura, determine quem pode escrever, quando os leitores verão o novo valor e quando ele estará durável. São três garantias diferentes.

Acesso concorrente pode produzir atualizações perdidas ou leituras inconsistentes. **Trava exclusiva** impede outras travas de leitura/escrita enquanto o escritor modifica; **trava compartilhada** permite vários leitores, mas impede escritor. **Trava obrigatória** é imposta pelo SO; **trava consultiva (*advisory*)** depende de cooperação: um processo que ignora a trava ainda pode acessar o arquivo. Em UNIX, `flock`/`fcntl` são normalmente consultivos; não suponha que todo `write` será automaticamente impedido. Travas podem ser por arquivo ou por região, conforme a interface.

A **semântica de compartilhamento** define quando alterações ficam visíveis:

| Semântica | Visibilidade |
|---|---|
| Imutável | Arquivo compartilhado não muda durante o compartilhamento. |
| UNIX | Modificações são visíveis às demais operações de leitura sobre o mesmo arquivo, respeitadas as regras de cache/sincronização. |
| Sessão | Alterações de uma sessão de abertura ficam visíveis para sessões iniciadas **depois do fechamento** da sessão que escreveu; quem já tinha o arquivo aberto pode manter uma visão anterior. |
| Transacional | Alterações passam a ser visíveis ao concluir/confirmar uma transação. |

A semântica de sessão favorece cache em sistemas distribuídos, mas sessões simultâneas podem ver versões diferentes. Ela não equivale a tornar toda escrita imediatamente visível.

### Conflitos entre processos

Imagine dois processos que leem o mesmo número, somam um e escrevem de volta. Sem coordenação, um incremento pode se perder, como na memória compartilhada. Trava exclusiva protege escrita; compartilhada permite várias leituras, desde que escritores não entrem. Mas uma trava **consultiva** só protege processos que concordam em consultá-la: o SO não impede um programa desobediente de escrever. Em trava obrigatória, a política é imposta aos acessos conflitantes. Travas por região aumentam paralelismo quando processos alteram partes distintas do arquivo.

Semântica de compartilhamento responde a outra pergunta: **quando uma escrita se torna visível?** A semântica UNIX busca uma visão das alterações imediatamente compartilhada; a de sessão deixa que uma abertura trabalhe com sua visão até fechar, quando uma nova sessão pode observar as mudanças. Trava e semântica não se substituem: pode haver regras de visibilidade e ainda ser necessário impedir atualizações conflitantes. Em uma linha do tempo, registre para cada processo o instante de abertura, escrita, leitura e fechamento para decidir o valor observado.

## 23.5 Controle de acesso

**Exemplo com diretórios:** suponha que `f` tenha permissão `rw-r-----` e pertence ao grupo de Ana. Ela pode ler `f` pelo grupo, mas se não tiver `x` em um diretório pai do caminho, não consegue alcançá-lo por aquele nome. Do mesmo modo, poder escrever os bytes de `f` não dá necessariamente permissão para remover seu nome: remoção altera o diretório que contém a entrada. Essa distinção entre operações no **conteúdo** e operações no **diretório** é central para entender permissões UNIX.

O SO usa identidade do usuário e permissões do arquivo para autorizar operações. Uma **ACL** pode listar direitos por usuário/grupo; o modelo UNIX básico usa nove bits `rwx` para **dono**, **grupo** e **outros**. Exemplo: `rwxr-x---` permite ao dono ler/escrever/executar, ao grupo ler/executar e aos outros nenhum acesso. Se `bruno` pertence ao grupo, mas não é dono, ele não pode modificar esse arquivo. Para diretórios, `x` permite atravessar/buscar nomes e `r` permite listar entradas; essas permissões não têm exatamente o mesmo sentido que em arquivos. A verificação de acesso normalmente ocorre ao abrir o arquivo, embora detalhes variem por SO e operação.

### Permissões por etapas

Leia `rwxr-x---` em três grupos de três: dono `rwx`, grupo `r-x`, outros `---`. Descubra primeiro a classe do usuário: se ele é dono, use a primeira; se não é dono mas pertence ao grupo aplicável, use a segunda; caso contrário, a terceira. Para abrir `/a/b/f`, também precisa de permissão de travessia nos diretórios `/`, `/a` e `/a/b`. Em diretório, `r` permite listar entradas e `x` permite buscar/atravessar; possuir `r` sem `x` pode permitir ver nomes sem acessar os arquivos. ACLs acrescentam regras mais específicas que os nove bits básicos.

## 23.6 Interface de biblioteca

A biblioteca C fornece `fopen`/`fclose`, `fread`/`fwrite` ou operações de caracteres, `ftell` para consultar posição e `fseek` para movê-la. Verifique retorno e erros: `read` pode devolver menos bytes que o pedido e `write` pode ser parcial. `fflush` descarrega o buffer da biblioteca para o SO; garantir persistência física pode exigir mecanismos adicionais do sistema. A trava de `FILE *` da biblioteca (como `flockfile`) coordena o uso desse fluxo dentro do programa e não deve ser confundida com a trava de arquivo do SO (`flock`/`fcntl`).

## Exercícios de fixação

1. Distinga `fd`, `FILE *`, inode e nome de caminho.
2. Compare travas obrigatórias/consultivas e exclusivas/compartilhadas.
3. Para semântica de sessão, marque abertura, escrita e fechamento de cada processo antes de decidir qual valor cada leitura vê.
4. Decodifique permissões por dono, grupo e outros, lembrando da busca nos diretórios do caminho.

**Fontes:** Maziero, *Sistemas Operacionais: Conceitos e Mecanismos*, cap. 23, pp. 288–300; lista de exercícios da disciplina, questões 83–85.

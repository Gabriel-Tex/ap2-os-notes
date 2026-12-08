# Capítulo 14 — Hardware de memória

Para compreender memória virtual, separe três perguntas: qual endereço o programa produz, onde o dado está na RAM e quem verifica se o acesso é permitido? A CPU produz endereços do processo; a MMU traduz e protege; o SO configura as estruturas usadas pela MMU. O capítulo compara três formas de tradução — partições, segmentos e páginas — antes de explicar por que as tabelas de páginas são multiníveis e por que uma TLB acelera seu uso. Paginação em disco virá depois: a tradução por páginas existe mesmo quando toda a memória usada está na RAM.

## 14.1 Tipos de memória

**Por que a hierarquia existe?** Seria desejável ter toda a memória tão rápida quanto os registradores, mas isso seria caro e limitado em capacidade. O sistema combina níveis: registradores guardam operandos imediatos; caches mantêm cópias de linhas recentemente usadas; RAM guarda páginas ativas; armazenamento secundário preserva dados sem energia e pode guardar páginas não residentes. O processador não “procura” manualmente um byte em todos os níveis: hardware e SO administram partes diferentes dessa hierarquia. A política funciona bem porque programas costumam repetir acessos e percorrer dados próximos.

A hierarquia vai de registradores e caches da CPU à RAM e ao armazenamento secundário. Quanto mais perto do processador, menor a latência e a capacidade, e maior o custo por byte. **Latência** é o tempo até iniciar o acesso; **taxa de transferência** é a quantidade transferida por tempo. Caches exploram a tendência de reutilizar dados próximos ou recentes. A RAM é volátil; disco/SSD são persistentes e muito mais lentos. Por isso, uma falta de página em disco custa muito mais que uma falha na TLB.

## 14.2 Memória física e 14.3 Espaço de endereçamento

Memória física é a RAM endereçável; parte do mapa de endereços físicos também pode corresponder a dispositivos. Um endereço tem largura finita: com `b` bits, há até `2^b` endereços distintos. Cada processo vê seu **espaço de endereçamento lógico/virtual**, separado dos demais; o endereço físico correspondente é determinado pela MMU. O SO controla os mapas e permissões para impedir que processos leiam ou alterem regiões alheias ou do núcleo.

## 14.4 Memória virtual

A CPU gera endereço virtual; a **MMU** o traduz em endereço físico e verifica proteção. Essa separação permite isolamento, realocação e um espaço virtual organizado independentemente da posição dos dados na RAM. Memória virtual não significa, por si só, usar disco: a paginação em disco é uma extensão estudada no capítulo 17. Endereço inválido ou acesso incompatível com permissões gera exceção ao núcleo.

## 14.5 Partições

Cada processo ocupa uma partição física contígua. A MMU guarda **base** e **limite** da partição ativa. Para endereço lógico `e`, se `0 ≤ e < limite`, então `físico = base + e`; caso contrário, ocorre violação. Exemplo do livro: base 41.000, limite 15.000, endereço 14.257 → físico 55.257. A troca de contexto atualiza esses registradores. É simples, mas limita o processo a uma região contígua e sofre com desperdício/fragmentação conforme o tamanho das partições.

## 14.6 Segmentos

O programa é dividido em regiões lógicas de tamanhos variáveis, como código, dados e pilha. Um endereço é `(segmento, deslocamento)`. A tabela de segmentos guarda base, limite e permissões. A MMU verifica se o deslocamento cabe no segmento e calcula `base[segmento] + deslocamento`. Há proteção e compartilhamento por segmento; em contrapartida, segmentos de tamanho variável exigem áreas físicas contíguas e podem causar **fragmentação externa**. Registradores/cache de descritores evitam consultar a tabela a cada acesso.

## 14.7 Páginas

**Tamanho da página é uma troca.** Páginas maiores exigem menos entradas de tabela para cobrir o mesmo espaço e podem aproveitar leituras sequenciais, mas aumentam desperdício no fim de regiões pequenas e transferem mais dados por falta. Páginas menores diminuem essa perda e permitem trazer somente o necessário, porém aumentam tabelas e pressão na TLB. O deslocamento dentro da página determina quantos bits inferiores não mudam durante a tradução: página de `2^k` bytes usa `k` bits de deslocamento.

Uma entrada de tabela válida não significa obrigatoriamente que a página é gravável; validade/presença, permissão e bits de uso são informações distintas. Quando um processo tenta escrever em página de código somente leitura, o SO deve rejeitar a violação. Quando tenta escrever em página marcada COW, a mesma proteção gera uma exceção **esperada**, que o SO trata criando uma cópia. É o contexto da entrada que decide a ação, não apenas o fato de haver exceção.

O espaço virtual é dividido em **páginas** de tamanho fixo; a RAM, em **quadros** do mesmo tamanho. O endereço virtual é `(número da página, deslocamento)`. A tabela de páginas traduz página → quadro; o deslocamento não muda. Para página de 4 KiB, os 12 bits inferiores são deslocamento; `página = endereço // 4096` e `deslocamento = endereço % 4096`. Endereço físico = `quadro × 4096 + deslocamento`. Páginas de um processo podem ocupar quadros não contíguos: elimina-se a exigência de uma área física única, mas pode haver **fragmentação interna** na última página.

Cada entrada da tabela pode conter quadro físico e bits de **presença/validade**, **leitura/escrita/execução**, **referência/acesso** e **modificação (*dirty*)**. Bit de presença ausente pode provocar falta de página; uma violação de permissão também provoca exceção, mas exige tratamento diferente. O bit *dirty* indica se é preciso gravar uma página modificada antes de substituí-la.

**Tabelas multiníveis** dividem o número da página em índices. Só são criadas subtabelas para regiões virtuais usadas, poupando memória em espaços esparsos; o custo é mais consultas à memória em um *page walk*. A **TLB** guarda traduções recentes na MMU: acerto evita percorrer a tabela, erro exige consulta às tabelas e possível inserção na TLB. **Falha na TLB não é falta de página**: a página pode estar na RAM e apenas sua tradução não estar no cache. Na troca de contexto, traduções devem ser isoladas por processo ou invalidadas quando necessário.

### Tradução de endereços sem pular etapas

O processo emite um **endereço virtual**, não um endereço direto de RAM. A MMU usa a configuração do processo ativo para encontrar o destino físico e validar o acesso. Em partições, primeiro verifica `e < limite`; só depois soma `base + e`. Se `e == limite`, o acesso já está fora da região, pois o último byte válido tem deslocamento `limite − 1`. Isso permite que o mesmo programa rode em diferentes posições físicas sem mudar suas referências internas.

Em segmentos, o endereço tem duas partes explícitas. Consulte a entrada do segmento, confira se ele existe, se a operação é permitida e se o deslocamento é menor que o tamanho; então some base e deslocamento. A separação permite, por exemplo, código de leitura/execução e dados de leitura/escrita. Porém, ao carregar e remover segmentos variáveis, surgem buracos entre eles. Uma soma de espaço livre suficiente pode não conter um buraco grande o bastante: é a fragmentação externa.

Em paginação, a página virtual não precisa ter relação numérica com o quadro físico. Exemplo: página de 4 KiB; endereço virtual `0x2345` é página `0x2` e deslocamento `0x345`. Se a tabela mapeia a página `0x2` ao quadro `0xA`, o físico é `0xA345`. A tradução conserva exatamente os 12 bits do deslocamento. O sistema pode mudar o quadro de uma página atualizando apenas sua entrada da tabela. Como páginas são uniformes, qualquer quadro livre serve; o desperdício fica sobretudo no fim das regiões que não ocupam a página inteira.

### Por que a paginação precisa de mais estruturas

**Exemplo de tabela em dois níveis:** suponha endereço virtual de 32 bits e páginas de 4 KiB. Sobram 20 bits para número da página. Se cada tabela ocupa uma página de 4 KiB e cada entrada usa 4 bytes, cabem 1024 entradas = 10 bits por nível. O endereço pode ser decomposto em **10 bits de diretório, 10 bits de tabela e 12 bits de deslocamento**. Uma região virtual não usada não precisa ter sua tabela de segundo nível alocada. Porém, sem TLB, a tradução pode exigir ler diretório e tabela antes de ler o dado. Com acerto na TLB, a MMU já tem o quadro e evita esse percurso.

Uma tabela plana pode ser enorme: com 32 bits de endereços virtuais, páginas de 4 KiB e entradas de 4 bytes, são `2^20` entradas e **4 MiB de tabela por processo**, mesmo se o processo usar poucas páginas. Multiníveis dividem a tabela em partes e só alocam as necessárias; os índices do endereço virtual selecionam, nível por nível, a entrada final. Em troca, cada falta de TLB exige percorrer níveis adicionais. A TLB reduz esse custo por explorar localidade: programas tendem a acessar repetidamente poucas páginas por um período.

Três resultados de acesso devem ser separados. **Acerto na TLB:** tradução pronta, com verificação de permissões. **Falha na TLB com página residente:** a MMU/OS obtém a tradução da tabela e pode guardá-la na TLB; não há leitura do arquivo/disco para obter a página. **Página ausente:** ocorre falta de página e o núcleo precisa trazê-la ou materializá-la. Um endereço não mapeado ou permissão violada pode resultar em erro do processo, em vez de carregamento. Os bits de acesso e modificação ajudam a política de substituição: página limpa pode ser descartada sem gravar seu conteúdo; página suja requer preservar as alterações.

Localidade **temporal** justifica manter uma página usada recentemente; localidade **espacial** justifica trazer um bloco que contém bytes vizinhos. Em um laço que percorre um vetor sequencial, muitos acessos usam a mesma página antes de passar à próxima. Em um programa que salta entre páginas aleatórias de um conjunto maior que a RAM, ambas as localidades são fracas e as faltas aumentam.

## 14.8 Segmentos e páginas; 14.9 Localidade

Sistemas podem combinar segmentação lógica com paginação física: o segmento fornece organização/proteção e cada segmento é dividido em páginas, reduzindo a fragmentação externa. **Localidade temporal**: endereço usado recentemente tende a ser reutilizado. **Localidade espacial**: endereços próximos tendem a ser usados em sequência. Isso explica o bom desempenho de caches, TLB e paginação sob cargas usuais; varreduras grandes ou padrões dispersos podem reduzir esses ganhos.

## Exercícios de fixação

- Compare partição (base/limite), segmento (base/limite por região) e página (mapeamento por blocos fixos).
- Para traduzir endereço paginado: separe página e deslocamento, consulte quadro e preserve deslocamento.
- Explique separadamente por que há tabela multinível (economia de memória) e TLB (velocidade).

**Fontes:** Maziero, *Sistemas Operacionais: Conceitos e Mecanismos*, cap. 14, pp. 161–183; lista de exercícios e prova da disciplina.

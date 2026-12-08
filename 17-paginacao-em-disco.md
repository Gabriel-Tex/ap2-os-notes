# Capítulo 17 — Paginação em disco

Até aqui, páginas foram unidades de mapeamento entre endereços virtuais e quadros de RAM. Neste capítulo, uma página também pode estar **fora da RAM**. A falta de página obriga o SO a obter seu conteúdo e talvez expulsar outra página. Como disco é muito lento, a escolha da vítima afeta fortemente o desempenho. O estudo segue uma ordem: mecanismo da falta, algoritmos de substituição, aproximações de LRU, conjunto de trabalho e, por fim, o que acontece quando a RAM não comporta as páginas ativas.

## 17.1–17.2 Estender a RAM e mecanismo básico

A paginação em disco mantém na RAM apenas parte das páginas virtuais; outras ficam em armazenamento secundário ou ainda não foram materializadas. Se a CPU acessa uma página ausente, a MMU gera **falta de página**. O núcleo verifica se o acesso é válido, localiza/cria o conteúdo, escolhe quadro livre ou uma vítima, grava a vítima se estiver modificada, carrega a página necessária, atualiza tabela de páginas/TLB e reinicia a instrução. Acesso inválido é erro de proteção, não um pedido legítimo de carregar página.

Como disco é muito mais lento que RAM, mesmo pequena taxa de faltas pode dominar o tempo médio de acesso. O SO busca minimizar faltas, escritas de páginas modificadas e custo de seleção. A escolha de vítima pode considerar uso recente, modificação e escopo local/global de substituição.

### A anatomia de uma falta de página

Ao acessar endereço virtual, a MMU consulta tradução e permissões. Se a página foi apenas retirada da RAM, o núcleo sabe onde obter seu conteúdo: área de troca ou arquivo que a respalda. Se a página é uma região anônima nova, pode criá-la preenchida com zeros. Primeiro confirma que o acesso é legítimo. Depois obtém quadro; se não há livre, escolhe vítima. Vítima limpa pode ser descartada se sua origem puder ser recuperada; vítima suja precisa ser gravada. O núcleo atualiza entradas e TLB, desbloqueia a tarefa e reinicia a instrução que falhou. Se o endereço é inválido, a resposta é falha do processo, não carregamento.

O tempo efetivo pode ser pensado como `(1−p) × tempo de acesso normal + p × custo da falta`, onde `p` é a probabilidade de falta. Mesmo `p` pequeno importa porque uma operação de disco é ordens de grandeza mais lenta. A política de substituição procura preservar páginas que provavelmente serão usadas em breve, mas essa previsão usa apenas informação do passado.

## 17.3 Algoritmos clássicos

**Exemplo curto com três quadros e cadeia `1, 2, 3, 1, 4`:** os três primeiros acessos causam faltas e enchem os quadros. O segundo acesso a 1 é acerto. Ao chegar 4, FIFO expulsa 1, pois foi a primeira carregada; LRU expulsa 2, pois 1 acabou de ser usada e 2 é a menos recente; OPT também expulsaria 2 ou 3 conforme os acessos futuros, que não aparecem nesse trecho. Esse exemplo isola a diferença essencial entre **tempo desde entrada** e **tempo desde último acesso**. Para calcular OPT, sempre é preciso conhecer o restante da cadeia.

RANDOM não usa histórico e por isso pode produzir contagens diferentes entre simulações da mesma cadeia. OPT é um limite inferior útil para comparar políticas, não uma política aplicável quando o futuro é desconhecido. LRU tende a ir bem se a localidade temporal for forte, mas pode falhar em varreduras sequenciais maiores que os quadros disponíveis: quando volta ao começo, as páginas antigas já saíram.

Uma **cadeia de referências** registra a sequência de números de páginas acessadas. Simule cada acesso: se já está nos quadros, é acerto; caso contrário, é falta, preencha quadro livre ou substitua uma vítima. Conte também as faltas iniciais.

| Algoritmo | Vítima | Ponto forte / limitação |
|---|---|---|
| FIFO | Página carregada há mais tempo | Simples; ignora uso recente e pode ter anomalia de Belady. |
| Ótimo (OPT) | Página cujo próximo uso está mais distante no futuro (ou nunca ocorre) | Menor número possível de faltas para a cadeia; referência teórica, pois futuro não é conhecido. |
| LRU | Página não acessada há mais tempo | Explora localidade temporal; LRU exato exige atualizar ordem/tempo em cada acesso, caro na prática. |
| RANDOM | Página sorteada | Muito simples, desempenho variável; útil como comparação. |

**FIFO usa ordem de entrada, não de último acesso.** Em LRU, um acerto torna a página a mais recentemente usada. Em OPT, olhe o restante da cadeia *depois* do acesso atual.

## 17.4 Aproximações de LRU

- **Segunda chance / relógio:** quadros em fila circular. Ao examinar candidato, se `R = 1`, zera `R` e passa adiante; se `R = 0`, escolhe-o. Evita atualizar lista a cada referência.
- **NRU:** usa bits de referência `R` e modificação `M`, preferindo classes `00`, `01`, `10`, `11` nessa ordem. Bits `R` são zerados periodicamente para representar uso recente. Prefere página limpa quando há escolha equivalente, pois página suja requer escrita.
- **Envelhecimento (Aging):** em intervalos, desloca o contador de cada página e insere o bit `R` no bit mais significativo; depois limpa `R`. Menor contador indica uso recente mais fraco. É aproximação por amostragem, não LRU exato.

### Como simular algoritmos sem errar

Use uma linha por referência e uma coluna por quadro. Em cada linha, marque **acerto** antes de tentar substituir: nenhuma vítima sai se a página já está na RAM. FIFO mantém a ordem de **entrada**; um acerto não a move. LRU mantém a ordem de **último acesso**; um acerto a atualiza. OPT olha, para cada quadro ocupado, a posição da próxima referência àquela página e escolhe a mais distante, incluindo “nunca mais”. Em caso de empate, documente sua escolha; a contagem de faltas geralmente não muda.

No relógio, o ponteiro anda circularmente. Se encontra `R=1`, zera e dá segunda chance; se encontra `R=0`, usa aquele quadro como vítima. No NRU, `R` é limpo periodicamente; a classe `00` é preferida a `01` porque a segunda exige escrita, e ambas são preferidas às recém-referenciadas. No Aging, cada período desloca o histórico e incorpora o `R` atual; histórico de poucos bits esquece acessos antigos. Esses mecanismos barateiam o rastreamento, mas não reproduzem exatamente a ordem LRU de todos os acessos.

## 17.5 Conjunto de trabalho

**Exemplo de fases:** um processo percorre repetidamente páginas `{A,B,C}` e depois muda para `{D,E,F}`. Na primeira fase, três quadros evitam novas faltas após as cargas iniciais. Na transição, ocorrerão faltas para D, E e F, mas depois a taxa volta a cair. Uma política que confunde essas faltas transitórias com falta permanente de RAM pode agir mal; é preciso observar a janela de referências. Se dois processos ativos exigem, ao mesmo tempo, conjuntos de 3 e 4 páginas e há somente 5 quadros disponíveis para ambos, algum conjunto ficará incompleto e substituições repetidas serão prováveis.

O **conjunto de trabalho** de um processo são as páginas referenciadas numa janela recente de execução. Localidade temporal e espacial fazem esse conjunto ser relativamente pequeno por períodos, embora mude ao longo do programa. Manter seus quadros na RAM reduz faltas; se a janela ou a fase de execução muda, o conjunto muda. O SO pode aproximar seu tamanho usando bits de referência, idades ou frequência de faltas. A política WSClock combina relógio, idade de página e estado de modificação.

## 17.6 Anomalia de Belady e 17.7 *thrashing*

Belady trata de uma **comparação entre quantidades de quadros para a mesma cadeia**, não de uma falta individual. FIFO pode mudar sua ordem de vítimas quando recebe mais quadros, e uma cadeia específica pode produzir mais faltas. Em OPT e LRU, a propriedade de pilha garante que as páginas residentes com k quadros estejam contidas nas residentes com k+1 quadros no mesmo ponto da sequência; por isso não apresentam a anomalia. *Thrashing*, por sua vez, é fenômeno de carga global: processos passam a competir por quadros necessários às suas fases atuais. Aumentar o grau de multiprogramação pode reduzir o uso útil da CPU porque o dispositivo de paginação vira gargalo.

A **anomalia de Belady** ocorre quando aumentar o número de quadros aumenta o número de faltas para a mesma cadeia. FIFO pode apresentá-la; OPT e LRU, algoritmos de pilha, não. Não conclua que mais RAM sempre reduz faltas sob qualquer política.

**Thrashing** é a situação em que processos passam grande parte do tempo trocando páginas, com pouco trabalho útil, porque a RAM não comporta os conjuntos de trabalho ativos. Sintomas: muitas faltas e E/S, CPU pouco produtiva. Aumentar multiprogramação pode piorar o quadro. Soluções incluem reduzir o número de processos ativos, ajustar alocação de quadros ou ampliar RAM; trocar de algoritmo sozinho pode não bastar.

### Conjunto de trabalho e sobrecarga

Um programa passa por **fases**: leitura de código, carregamento de dados, laço sobre um vetor, gravação. Cada fase tem páginas usadas repetidamente. A janela de referências escolhida determina o conjunto de trabalho observado: curta demais ignora páginas ainda úteis; longa demais inclui páginas de fases antigas. Se a soma dos conjuntos de trabalho dos processos ativos ultrapassa a RAM, as vítimas escolhidas serão usadas de novo logo em seguida. O sistema passa a fazer E/S de paginação quase continuamente: *thrashing*. Suspender temporariamente alguns processos reduz a disputa e pode aumentar a produção total, mesmo com menos processos executando simultaneamente.

## Exercícios de fixação

1. Monte tabela com referência, conteúdo dos quadros, vítima e falta/acerto para FIFO, OPT e LRU.
2. Explique por que LRU exato é caro e simule relógio, NRU ou Aging.
3. Relacione localidade, conjunto de trabalho, faltas de página e *thrashing*.

**Fontes:** Maziero, *Sistemas Operacionais: Conceitos e Mecanismos*, cap. 17, pp. 205–225; lista de exercícios, prova e segunda chamada da disciplina.

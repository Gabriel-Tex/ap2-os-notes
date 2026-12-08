# Capítulo 21 — Discos rígidos

Discos rígidos acrescentam uma restrição física à E/S: a cabeça precisa se mover e o prato precisa girar. Por isso, a ordem de pedidos pode mudar bastante o tempo total. Primeiro veremos como a geometria e o endereçamento se relacionam; depois, como algoritmos escolhem o próximo pedido; por fim, como vários discos podem ser combinados em RAID. Ao fazer contas, separe três medidas: movimento da cabeça, capacidade útil e tolerância a falhas. Um arranjo rápido pode não ter redundância.

## 21.1–21.2 Estrutura física

Um disco rígido (HDD) tem pratos magnéticos giratórios, faces, cabeças de leitura/escrita e um braço que posiciona as cabeças. Cada face tem **trilhas** concêntricas, divididas em **setores**; as trilhas de mesmo raio nas várias faces formam um **cilindro**. O setor/bloco físico é a unidade de transferência. Para acessar um bloco, o mecanismo posiciona a cabeça (**tempo de busca**, *seek*), espera o setor passar sob ela (**latência rotacional**) e transfere os dados. Aproximadamente, `tempo total = busca + rotação + transferência + overhead`. Pedidos próximos podem reduzir busca; esse raciocínio é próprio de HDDs, não de SSDs sem partes móveis.

### Pensando o custo de uma leitura

O tempo de busca depende de quanto o braço precisa se mover; a latência rotacional depende da posição angular do setor quando a cabeça chega à trilha; a transferência depende do tamanho do pedido e taxa do disco. Mesmo um bloco pequeno pode demorar muito se cabeça e setor estiverem longe. Leituras sequenciais aproveitam o posicionamento já feito. Por isso os algoritmos de escalonamento tentam reduzir movimentos, embora não controlem perfeitamente o tempo rotacional. Em SSD, não há braço nem rotação; copiar esses algoritmos mecânicos sem adaptação não traz o mesmo ganho.

Para simular SCAN e LOOK, desenhe uma reta de 0 até o maior bloco. Marque a cabeça inicial e a direção. Em **SCAN**, atenda os pedidos encontrados e vá até a borda antes de inverter; em **LOOK**, inverta no último pedido. As variantes **circulares** atendem apenas em uma direção; o retorno à outra ponta ou ao primeiro pedido do outro lado não atende pedidos intermediários. A distância percorrida no retorno ainda pode contar para movimento físico. Se o enunciado não define direção inicial, apresente a hipótese usada antes do cálculo.

## 21.3 Interface de acesso

O endereçamento antigo **CHS** identifica cilindro, cabeça/face e setor. **LBA** apresenta ao SO uma sequência linear de blocos lógicos; o firmware faz o mapeamento interno, que não precisa refletir de modo simples a geometria física. O controlador recebe comandos de leitura/escrita de blocos e informa conclusão/erro. O livro cita interfaces históricas e usuais, como ATA/SATA e SCSI/SAS. Capacidade, latência e taxa de transferência são medidas diferentes.

## 21.4 Escalonamento de acessos

O escalonador vê uma **fila de pedidos**, não o futuro completo. FCFS preserva a ordem de chegada; SSTF escolhe o vizinho mais próximo da cabeça **na posição atual** e recalcula após cada serviço. SCAN e LOOK usam uma direção, por isso podem deixar um pedido próximo atrás da cabeça para a próxima varredura. Essa escolha melhora a regularidade do atendimento e reduz a inanição que SSTF pode causar. Em exercícios estáticos, todos os pedidos são conhecidos no começo; em operação real, novas solicitações chegam e a política pode precisar equilibrar prazo e movimento.

Como vários processos pedem blocos ao mesmo tempo e a cabeça só atende um acesso de cada vez, o SO/controlador escolhe uma ordem. Para exercícios, **deslocamento total** é a soma `Σ |posição seguinte − posição atual|`, incluindo deslocamentos até bordas quando o algoritmo realmente os faz. Declare sempre posição inicial, direção inicial, limites do disco e se pedidos novos chegam.

| Algoritmo | Regra | Vantagem e limite |
|---|---|---|
| **FCFS** | Ordem de chegada | Simples e previsível; pode mover muito a cabeça. |
| **SSTF** | Pedido mais próximo da posição atual | Geralmente reduz busca; pedidos distantes podem sofrer inanição. |
| **SCAN** | Varre numa direção até a extremidade, depois inverte | Atendimento mais regular; pode percorrer trecho sem pedidos. |
| **C-SCAN** | Atende numa direção; ao chegar à extremidade, retorna à outra sem atender na volta | Espera mais uniforme; o retorno compõe o movimento físico. |
| **LOOK** | Como SCAN, mas inverte no último pedido daquela direção | Evita ir até a borda sem necessidade. |
| **C-LOOK** | Como C-SCAN, mas salta do último pedido ao primeiro pedido pendente do outro lado | Evita ida desnecessária às bordas. |

**Exemplo do livro:** cabeça em 500; pedidos `278, 914, 447, 71, 161, 659, 335`. FCFS percorre **2.613 blocos**; SSTF atende `447, 335, 278, 161, 71, 659, 914` e percorre **1.272 blocos**. SSTF não garante o menor percurso global. Em SCAN/C-SCAN, movimentação até a extremidade conta se a variante definida pelo enunciado de fato chega até ela; LOOK/C-LOOK param no último pedido. Uma fila que recebe continuamente pedidos pode ter comportamento diferente da simulação estática.

## 21.5 Sistemas RAID

**Paridade em linguagem simples:** para blocos correspondentes de dados, calcula-se um bloco redundante que permite reconstruir um bloco perdido quando outro disco ainda contém os demais. Em RAID 4, a paridade fica em um disco dedicado, que pode virar gargalo de escrita. RAID 5 distribui os blocos de paridade entre discos. RAID 6 guarda redundância suficiente para recuperar duas perdas simultâneas. A capacidade útil subtrai o equivalente a um disco em RAID 5 e dois em RAID 6, supondo discos iguais. A reconstrução após falha lê intensamente os discos restantes; durante esse período o arranjo está mais vulnerável e pode ficar mais lento.

RAID 0 não tem paridade nem cópia: qualquer falha de disco compromete o volume lógico. RAID 1 com dois discos guarda a mesma informação duas vezes e tolera a perda de um deles. Um RAID 10 de quatro discos combina dois espelhos com distribuição; sua capacidade é metade do total, mas a quantidade de falhas toleradas depende de **quais** discos de cada par falham. Por isso “pode falhar dois discos” sem indicar os pares não descreve completamente a tolerância do RAID 10.

**RAID** combina discos físicos em um volume lógico para buscar desempenho, capacidade ou tolerância a falhas. Pode ser implementado por controladora ou software. **Redundância não substitui backup:** apagamento acidental ou corrupção lógica pode afetar todas as cópias. Considere `N` discos iguais de capacidade `T`:

| Nível | Organização | Espaço útil | Falhas toleradas | Principal troca |
|---|---|---:|---:|---|
| **RAID 0 (striping)** | Faixas de dados distribuídas | `N×T` | 0 | Boa transferência; falha de um disco perde o volume. |
| **RAID 1** | Espelhamento completo | `T` | Até `N−1`, se todos contêm a mesma cópia | Alta redundância, custo de capacidade. |
| **RAID 4** | Blocos de dados + disco exclusivo de paridade | `(N−1)×T` | 1 | Escritas podem saturar disco de paridade. |
| **RAID 5** | Blocos de dados + paridade distribuída | `(N−1)×T` | 1 | Equilibra capacidade e tolerância; escritas exigem atualizar paridade. |
| **RAID 6** | Paridade/código redundante adicional distribuído | `(N−2)×T` | 2 | Mais proteção, maior custo de escrita e espaço. |

O livro também chama de **RAID 0 linear** a concatenação dos discos: ocupa `N×T`, sem redundância e com menos paralelismo para acessos concentrados que o *striping*. **RAID 2** distribui dados em bits com código corretor; **RAID 3**, em bytes com paridade dedicada; ambos são pouco usados. **RAID 1+0 (10)** combina espelhos e faixas; a tolerância depende de quais discos falham. Não interprete os números dos níveis como uma ordem de qualidade.

**Exemplo:** quatro discos de 8 TB: RAID 0 = 32 TB úteis, sem tolerância; RAID 1 com quatro cópias = 8 TB úteis, até três falhas; RAID 5 = 24 TB úteis, uma falha; RAID 6 = 16 TB úteis, duas falhas. Se a questão disser “RAID 1” como pares espelhados combinados em RAID 10, a capacidade será diferente: leia a topologia exata.

### Entendendo a redundância de RAID

*Striping* distribui faixas entre discos para trabalhar em paralelo, mas uma falha pode destruir partes de praticamente todos os arquivos do volume. Espelhamento grava cópias completas: leitura pode escolher uma cópia, mas cada escrita precisa atualizar as réplicas. Paridade permite reconstruir dados de um disco falho a partir dos demais; é menos custosa em capacidade que espelhamento completo, porém escrita pequena pode exigir ler dados/paridade antigos e gravar novos, além de sobrecarregar o arranjo durante reconstrução. RAID 6 mantém informação suficiente para duas falhas simultâneas. “Tolerar uma falha” significa continuar com dados recuperáveis nessa condição, não que o arranjo dispense reparar rapidamente o disco defeituoso.

## Exercícios de fixação

1. Simule FCFS, SSTF, SCAN, C-SCAN, LOOK e C-LOOK, desenhando a ordem de serviço e somando cada deslocamento.
2. Diferencie tempo de busca, latência rotacional e transferência.
3. Calcule capacidade e falhas toleradas em RAID 0, 1, 5 e 6; explique o custo das escritas com paridade.

**Fonte:** Maziero, *Sistemas Operacionais: Conceitos e Mecanismos*, cap. 21, pp. 262–276.

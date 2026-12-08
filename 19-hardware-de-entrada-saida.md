# Capítulo 19 — Hardware de entrada/saída

Uma aplicação pede leitura ou escrita, mas o dispositivo físico não executa chamadas de sistema. Entre os dois há o controlador, o barramento, registradores de comando/status/dados e o driver que será estudado no próximo capítulo. Aqui o foco é no hardware: como a CPU chega ao dispositivo e como o dispositivo avisa a CPU de que algo aconteceu. Interrupções são especialmente importantes porque permitem atender eventos sem ficar perguntando continuamente ao controlador se ele terminou.

## 19.1 Introdução

Dispositivos de entrada capturam dados do ambiente (teclado, sensores); os de saída atuam sobre ele (tela, alto-falante); muitos fazem ambas as funções (disco, rede). Eles variam em velocidade, unidade de transferência e forma de controle. O SO oferece uma interface uniforme às aplicações e coordena o acesso ao hardware.

## 19.2 Componentes de um dispositivo

Um dispositivo costuma ter um componente físico, um **controlador** eletrônico e, muitas vezes, um buffer. O controlador recebe comandos, armazena/transfere dados, informa estado e pode executar *firmware* em um microcontrolador. **Driver** é o software do SO que conversa com o controlador; não se confunde com o controlador nem com o firmware. Sensores convertem sinais físicos em dados; atuadores fazem a conversão inversa.

## 19.3 Barramentos de acesso

**Dados, endereços e controle** desempenham papéis diferentes. O endereço identifica a porta/registrador ou área a acessar; sinais de controle indicam leitura, escrita e outras condições; linhas de dados transportam o valor. Dispositivos rápidos exigem grande taxa de transferência e podem disputar largura de banda do barramento. Um controlador pode ter um buffer interno para receber dados em uma velocidade e entregá-los em outra. A arquitetura northbridge/southbridge do livro serve para visualizar camadas de conexão; em PCs mais novos, algumas funções foram integradas à CPU e outras ficaram no PCH. Na prova, use o modelo especificado pelo enunciado.

Barramentos ligam CPU, memória e controladores e transportam endereços, dados e sinais de controle. Sua largura e velocidade limitam a transferência. O livro ilustra PCs com **northbridge** (RAM e conexões rápidas) e **southbridge** (USB, SATA, áudio e outras E/S). Na arquitetura Intel mais recente cobrada na lista, RAM e principais conexões PCIe ligam-se diretamente à CPU; o **PCH** reúne muitos controladores de E/S e comunica-se com a CPU por DMI. O princípio é o mesmo: dispositivos diferentes compartilham caminhos de acesso com capacidades distintas.

## 19.4 Interface de acesso

O controlador expõe registradores ou **portas de E/S**. O driver lê o registrador de **status** para saber se há dado, conclusão ou erro; escreve no de **controle** para emitir comandos e configurar o dispositivo; lê/escreve registradores de **dados** para transferir bytes. Uma operação típica é: configurar, iniciar, aguardar conclusão, verificar status e tratar erros. A interface exata depende do controlador.

### Seguindo uma operação no hardware

Para enviar um byte a um dispositivo simples, o driver pode consultar o registrador de status até ver “pronto”, escrever o byte no registrador de dados e acionar um comando no registrador de controle. O controlador transforma isso na operação física e atualiza status. Para receber dados, o sentido do registrador de dados se inverte. Em um disco ou placa de rede real, buffers, filas e DMA tornam a sequência mais elaborada, mas a distinção entre **comando**, **estado** e **dados** permanece.

O barramento transporta a comunicação entre CPU e controlador; o dispositivo pode ter firmware que traduz comandos gerais em ações mecânicas/eletrônicas. O driver precisa conhecer a interface do controlador, não cada detalhe físico interno. Uma porta mapeada em memória parece endereço de memória para as instruções da CPU, mas seu efeito é controlar hardware: leituras/escritas podem ter efeitos colaterais, razão pela qual não se deve tratá-la como RAM comum em cache.

## 19.5 Endereçamento de portas

- **E/S mapeada em portas:** registradores do dispositivo ficam em espaço de endereços próprio, acessado por instruções específicas (como `IN`/`OUT` em x86).
- **E/S mapeada em memória (MMIO):** registradores ocupam endereços do mapa físico e são acessados com operações de memória, respeitando regras especiais de ordenação e cache.

O acesso a essas interfaces é controlado pelo núcleo. Um endereço de porta e um endereço de RAM com o mesmo número não são a mesma coisa na E/S mapeada em portas.

## 19.6 Interrupções

**Exemplo do teclado:** uma tecla é pressionada, o controlador registra um código e gera IRQ. O PIC/APIC encaminha o evento. A CPU pausa a tarefa corrente, entra no tratador, lê o código do controlador e reconhece a interrupção. O SO guarda o evento em um buffer/fila e permite que a tarefa interessada continue quando apropriado. O tratador não precisa executar toda a lógica da aplicação que receberá a tecla; seu trabalho imediato é responder ao hardware e preservar o evento. Se o dispositivo gerar eventos mais rápido do que o sistema os remove do buffer, podem ocorrer perdas.

Uma **IRQ** é um aviso assíncrono do controlador, por exemplo, fim de uma leitura. A CPU conclui a instrução apropriada, salva o contexto necessário, entra no tratador indicado pelo **vetor de interrupções**, reconhece a causa, atende o evento e retoma a execução anterior. Um **PIC/APIC** recebe linhas de IRQ, aplica máscaras e prioridades e encaminha a interrupção à CPU; não executa o tratador. O tratador deve ser breve para que outros eventos não se percam.

**Exceção** e **interrupção de dispositivo** podem usar mecanismo de despacho semelhante, mas têm causas diferentes. Uma falta de página é **síncrona**, provocada pela instrução que acessou memória; uma interrupção de disco é **assíncrona**, emitida pelo controlador quando um evento ocorre. Interrupções permitem à CPU executar outras tarefas em vez de testar continuamente o estado do dispositivo.

### Da IRQ ao retorno à tarefa

Quando o dispositivo termina, sinaliza sua linha de IRQ ao controlador de interrupções. O PIC/APIC pode priorizar ou mascarar pedidos e encaminha um vetor à CPU. A CPU salva o contexto exigido pela arquitetura, passa ao modo apropriado e executa o tratador. O tratador identifica a causa, reconhece o evento para que a IRQ não se repita indevidamente e agenda o trabalho de driver necessário. Por fim, a CPU restaura o contexto e pode voltar à tarefa anterior ou deixar o escalonador escolher outra. O hardware não executa o driver por conta própria: a CPU executa o código do tratador.

Uma exceção síncrona, como falta de página, está ligada a uma instrução concreta e em muitos casos precisa ser tratada antes que ela possa terminar. Já a chegada de pacote ou conclusão de disco pode ocorrer entre instruções de qualquer tarefa. Ambos levam o controle ao núcleo, mas a origem e a ação corretiva diferem.

### Por que há várias formas de conectar e avisar

Um teclado produz poucos bytes esporádicos; um disco ou placa de rede pode transferir blocos grandes. Uma interface única de baixo nível para todos eles desperdiçaria características importantes. Barramentos e controladores padronizam a conexão elétrica/lógica, mas cada dispositivo ainda expõe comandos próprios; o driver traduz esses comandos para a interface que o SO oferece. Buffers no controlador absorvem diferenças temporárias de velocidade entre dispositivo, barramento e CPU.

Interrupções resolvem o problema de **descobrir quando ocorreu um evento**, não necessariamente de **mover todos os dados**. Um dispositivo pode interromper a CPU para avisar que um byte chegou; outro pode transferir megabytes por DMA e interromper uma única vez ao fim. Máscaras de IRQ podem suspender temporariamente certos avisos; prioridades decidem qual evento é tratado primeiro quando há vários pendentes. Se o tratador gastar muito tempo, buffers podem encher e eventos podem se perder. Por isso o tratamento costuma ser dividido em uma parte imediata e outra adiada no software de E/S.

**Mapa mental:** CPU executa driver; driver escreve registradores; controlador executa comando físico; barramento transporta dados/sinais; PIC/APIC encaminha IRQ; CPU executa tratador. Cada componente tem papel próprio.

## Exercícios de fixação

1. Distinga controlador, firmware, driver, barramento e PIC.
2. Indique quem lê/escreve status, controle e dados.
3. Explique a sequência de uma IRQ e compare-a com uma falta de página.
4. Situe northbridge/southbridge (modelo do livro) e PCH (arquitetura Intel mais recente).

**Fontes:** Maziero, *Sistemas Operacionais: Conceitos e Mecanismos*, cap. 19, pp. 234–246; lista de exercícios da disciplina, questões 71–75.

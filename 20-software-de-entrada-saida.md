# Capítulo 20 — Software de entrada/saída

O capítulo anterior mostrou os sinais e registradores disponíveis no hardware. Agora seguimos a operação pelo software: a chamada da aplicação atravessa camadas genéricas até o driver, que conhece o controlador concreto. Enquanto o dispositivo trabalha, a tarefa pode dormir e a CPU executar outra. O driver pode escolher polling, interrupções ou DMA conforme o custo da transferência. Ao final, tratadores de interrupção completam a operação e acordam quem pediu os dados. Entender esse percurso inteiro é mais útil que memorizar três definições isoladas.

## 20.1–20.2 Arquitetura em camadas

Uma chamada de E/S percorre, em termos gerais: **aplicação → chamada de sistema → camada de alto nível** (sistema de arquivos ou rede) **→ interface genérica da classe de dispositivo → driver → controlador → dispositivo**. A volta passa pelo tratamento de conclusão/erro. As camadas superiores trabalham com arquivos, diretórios ou sockets; o driver traduz pedidos genéricos em comandos e registradores específicos. Assim, aplicações não precisam conhecer cada modelo físico.

## 20.3 Classes de dispositivos

Classificar o dispositivo orienta a interface genérica. Em um disco, faz sentido pedir “leia bloco 120”: blocos têm posição. Em um teclado, faz sentido consumir o próximo caractere/evento disponível, não buscar o “caractere 120” do teclado. Em rede, a unidade pode ser pacote e a aplicação normalmente usa sockets para enviar ou receber comunicação. O hardware pode transferir blocos internamente mesmo quando a aplicação enxerga fluxo: a classe descreve a abstração oferecida pelo SO, não cada detalhe eletrônico.

| Classe | Unidade e acesso | Exemplo/interface |
|---|---|---|
| **Caractere** | Fluxo sequencial de bytes; em geral sem acesso aleatório a posições | Teclado, terminal. |
| **Bloco** | Blocos endereçáveis, leitura/escrita em posições específicas | Disco rígido, SSD. |
| **Rede** | Pacotes/mensagens enviados e recebidos | Placa de rede, normalmente exposta à aplicação por sockets. |

A classe é uma abstração do SO: por exemplo, áudio pode ser oferecido como fluxo de bytes embora o hardware opere em blocos de amostras. A interface genérica converte a forma usada pela aplicação na operação do controlador.

## 20.4 Drivers

O driver fica entre interface genérica e controlador. Ao receber “leia estes blocos”, ele prepara endereços, tamanho, direção e comando no formato do controlador. Também precisa saber quando o dispositivo está pronto, interpretar códigos de erro, recuperar-se quando possível e entregar conclusão à camada superior. Drivers podem manter filas para vários pedidos e buffers para alinhar unidades de transferência. Um driver incorreto pode escrever registradores errados ou endereços de DMA inválidos, por isso costuma executar com privilégios e exige cuidado especial.

O **driver** inicializa e configura o dispositivo, implementa leitura/escrita e outras operações de sua classe, gerencia filas/buffers e erros e responde a eventos/interrupções. Geralmente executa em modo núcleo; uma falha nele pode afetar todo o sistema. O driver não é o circuito controlador nem o firmware embarcado. Interfaces padronizadas permitem que o SO use drivers diferentes por trás da mesma operação genérica.

## 20.5 Estratégias de interação

| Estratégia | Transferência e papel da CPU | Quando convém |
|---|---|---|
| **E/S programada / polling (PIO)** | CPU consulta repetidamente status e move os dados via registradores do controlador. Pode ocupar a CPU esperando. | Operação muito curta, quando o custo de uma interrupção supera a espera, ou em contextos simples. |
| **Por interrupção** | CPU inicia a operação; controlador avisa quando precisa de serviço ou conclui. A CPU ainda pode mover cada byte/palavra. | Dispositivo mais lento, eventos esporádicos; libera CPU entre eventos, mas muitas IRQs custam caro. |
| **DMA** | CPU configura origem/destino, tamanho e direção; controlador DMA/dispositivo transfere diretamente entre dispositivo e RAM; CPU recebe aviso ao final. | Blocos grandes e alta taxa; reduz cópias intermediadas pela CPU e número de IRQs. |

**Exemplo da lista:** leitura de 64 KiB byte a byte, supondo uma IRQ por byte na modalidade por interrupção e uma ao fim do DMA: polling = **0 IRQs** e CPU ativa testando/lendo; por interrupção = **65.536 IRQs** e CPU atende cada byte; DMA = **1 IRQ** e CPU configura a operação, trabalha em outras tarefas e trata a conclusão. Esses números dependem das hipóteses do enunciado; controladores reais podem agrupar eventos. DMA ainda usa o barramento de memória e requer cuidado com endereços/buffers e coerência de cache.

### O que muda entre espera ocupada, interrupção e DMA

Em polling, a CPU pergunta repetidamente “terminou?”; isso pode ser eficiente se a resposta vier em pouquíssimas instruções, pois evita custo de entrada/saída do tratador. Se o dispositivo demora milissegundos, desperdiça CPU. Com interrupção, a tarefa iniciadora pode dormir e a CPU executar outra; ao concluir, o dispositivo avisa. Porém, receber uma IRQ por byte em uma transferência grande obriga a CPU a mover todos os bytes e atender milhares de eventos. DMA transfere o bloco entre RAM e controlador sem a CPU executar uma instrução de cópia por byte; ela ainda configura, valida e trata a conclusão.

**Interrupção e DMA não são alternativas exclusivas.** Uma transferência DMA geralmente termina com uma IRQ. Da mesma forma, “E/S assíncrona” para a aplicação e “DMA” para o hardware descrevem níveis diferentes: o primeiro fala de quando a chamada retorna, o segundo de quem move os dados. O driver pode agrupar interrupções para reduzir sobrecarga, respeitando a latência aceitável. Coerência de cache também importa: antes/depois do DMA, a CPU e o dispositivo devem concordar sobre quais bytes estão atualizados.

## 20.6 Tratamento de interrupções em dois níveis

Em uma placa de rede, a chegada de pacote pode gerar uma IRQ. O **top half** identifica a origem, reconhece o evento e agenda processamento; o **bottom half** examina descritores/buffers, constrói a representação do pacote, entrega-o à pilha de rede e pode acordar processos esperando dados. Dividir o trabalho impede que uma longa análise de pacote bloqueie o tratamento imediato de outras IRQs. A separação também permite agrupar múltiplos pacotes num período de alta taxa, reduzindo custo por evento.

O **primeiro nível** (*FLIH*, *top half*) executa logo após a IRQ: reconhece/mascara o evento quando preciso, coleta o mínimo de estado e agenda o restante. Deve ser rápido, pois prolongar esse trecho pode atrasar outras interrupções e perder dados. O **segundo nível** (*SLIH*, *bottom half*) processa o trabalho adiado, como pacotes, buffers e conclusão de requisições, com menos restrições. No Linux, mecanismos de trabalho adiado incluem *softirqs*, *tasklets*, *workqueues* e tratamento em threads, conforme o contexto. A separação permite responder prontamente ao hardware sem fazer todo o trabalho no contexto mais restrito.

### Percurso de `read(fd, buf, 4096)` sem cache

1. O processo entra no núcleo pela chamada `read`; o descritor identifica o arquivo e sua posição.
2. O sistema de arquivos determina o bloco necessário e consulta a camada de blocos; como não está em cache, envia a requisição ao driver.
3. O driver programa o controlador (usualmente com DMA) e o processo solicitante fica bloqueado aguardando E/S; o escalonador executa outra tarefa.
4. O dispositivo lê o bloco e o controlador o transfere para RAM. Uma IRQ informa a conclusão; tratadores e driver verificam resultado e acordam o processo.
5. A camada de arquivos atualiza cache/posição e entrega os bytes ao buffer de usuário; `read` retorna quantidade lida ou erro. O detalhe de cópias e cache depende da implementação.

### Camadas e bloqueio num caso concreto

Se `read` não encontra o bloco no cache, o VFS/sistema de arquivos converte posição do arquivo em bloco lógico e a camada de blocos o associa à requisição do dispositivo. O driver prepara a operação e a tarefa solicitante dorme em uma fila de espera; **dormir** significa deixar a CPU livre, não que o processo tenha terminado. A conclusão do controlador chega como IRQ. O primeiro nível reconhece rapidamente o evento; o segundo nível/driver verifica sucesso, conclui a requisição e acorda a tarefa. Quando escalonada, ela recebe os dados e `read` retorna. Se houver erro, a camada superior pode tentar novamente ou devolver erro, conforme política.

## Exercícios de fixação

- Compare polling, interrupções e DMA pelo uso da CPU, pelo caminho dos dados e pelo número de IRQs.
- Explique classes de dispositivo, função do driver e divisão *top half*/*bottom half*.
- Descreva o percurso completo da leitura de arquivo e o momento em que o processo dorme e acorda.

**Fontes:** Maziero, *Sistemas Operacionais: Conceitos e Mecanismos*, cap. 20, pp. 247–261; lista de exercícios da disciplina, questões 76–80.

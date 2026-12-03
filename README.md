#pratica-threads-python-multitarefas

Outras opções:

sistemas-multitarefas-threads
concorrencia-com-threads-python
pratica1-threads-es
multitarefa-python-threading
simulacao-io-com-threads
README.md
Prática 1 - Sistemas Multitarefas com Threads em Python
Descrição

Este projeto demonstra os conceitos fundamentais de concorrência utilizando threads em Python. O programa compara duas abordagens de execução de tarefas simuladas de entrada e saída (E/S):

Execução Sequencial: as tarefas são executadas uma após a outra, aguardando a conclusão de cada atividade antes de iniciar a próxima.
Execução Concorrente com Threads: as tarefas são executadas simultaneamente por meio da biblioteca threading, permitindo que seus períodos de espera ocorram em paralelo.

Para simular operações de E/S, como consultas a sensores, acesso a bancos de dados e envio de relatórios, o programa utiliza pausas controladas com time.sleep(). Dessa forma, é possível observar como o uso de múltiplas threads reduz o tempo total de execução em aplicações limitadas por espera de recursos externos.

Além disso, a prática apresenta conceitos importantes como:

Criação e gerenciamento de threads;
Utilização dos métodos start() e join();
Compartilhamento de dados entre threads;
Sincronização da execução;
Comparação de desempenho entre execução sequencial e concorrente;
Aplicação de concorrência em tarefas de entrada e saída (E/S).
Tecnologias Utilizadas
Python 3.9+
Biblioteca threading
Biblioteca time
Estrutura das Tarefas

O programa simula as seguintes operações:

Consulta ao sensor
Leitura do banco de dados
Envio do relatório

Cada atividade possui um tempo de espera específico, representando operações comuns de E/S encontradas em sistemas reais.

Objetivo da Prática

Compreender os fundamentos dos sistemas multitarefas utilizando threads, analisando como a execução concorrente pode melhorar o desempenho de aplicações que dependem de operações com tempo de espera, como acesso a arquivos, bancos de dados, APIs e serviços de rede.

Resultado Esperado

Ao executar o programa, será exibida a comparação do tempo gasto em cada abordagem. Normalmente, a execução utilizando threads apresenta menor tempo total, pois as tarefas aguardam recursos externos simultaneamente, aproveitando melhor o período de espera.

Execução
Shell
python pratica1_multitarefas.py
Conceitos Demonstrados
Concorrência
Multitarefa
Threads
Sincronização
Operações de Entrada e Saída (E/S)
Compartilhamento de Dados
Medição de Desempenho

Autor: Alef Souza Pertence
 Disciplina: Aplicações de sistema de alto desempenho
 Prática: Sistemas Multitarefas utilizando Threads em Python.

 

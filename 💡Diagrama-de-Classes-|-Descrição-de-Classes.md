![image](https://github.com/joao-vitor12/Web-Championships/assets/126192314/a34e216c-bf13-42fb-aa11-c233a0ac982a)

|  Nome Classe | Locatário |
| ------------- | ------------- |
| **Descrição**  |  Esta classe armazena informações sobre o locatário  |
| **Atributos**  | Seus atributos são:  **nome_loc** do tipo string; **tel_loc** do tipo string |
| **Métodos**  | getContLoc(): responsável por retornar o contato do locatário |
| **Associação**  |  |
***
|  Nome Classe | Organizador |
| ------------- | ------------- |
| **Descrição**  |  Esta classe armazena informações sobre o organizador  |
| **Atributos**  | Seus atributos são:  **nome_org** do tipo string; **tel_org** do tipo string |
| **Métodos**  | getContOrg(): responsável por retornar o contato do organizador |
| **Associação**  |  |
***
|  Nome Classe | Participante |
| ------------- | ------------- |
| **Descrição**  |  Esta classe armazena informações sobre o participante  |
| **Atributos**  | Seus atributos são:  **nome_part** do tipo string; **tel_part** do tipo string |
| **Métodos**  | getContPart(): responsável por retornar o contato do participante |
| **Associação**  |  |
***
|  Nome Classe | Inscricao |
| ------------- | ------------- |
| **Descrição**  |  Esta classe armazena informações referentes a cada inscrição realizada em um campeonato  |
| **Atributos**  | Seus atributos são:  **numero_ins** do tipo int |
| **Métodos**  | gerarIns(): gera uma inscrição a um participante; cancelaIns(): responsável por cancelar a inscrição de um participante |
| **Associação**  |  |
***
|  Nome Classe | Time |
| ------------- | ------------- |
| **Descrição**  |  Esta classe armazena informações referentes aos jogadores contidos no time de um participante  |
| **Atributos**  | Seus atributos são:  **nome_time** do tipo string; **nome_jog** do tipo string |
| **Métodos**  | getNomeTime(): responsável por retornar o nome do time; getNomeJog(): responsável por retornar o nome dos jogadores |
| **Associação**  |  |
***
|  Nome Classe | Campeonato |
| ------------- | ------------- |
| **Descrição**  |  Esta classe armazena informações sobre os campeonatos  |
| **Atributos**  | Seus atributos são:  **nome** do tipo string; **modalidade** do tipo string; **num_ins** do tipo int; **num_max** do tipo int |
| **Métodos**  | mostraDescri(): mostra uma descrição do campeonato, contendo informações sobre o nome, modalidade e número de inscritos máximo e no momento; verificaCap(): compara o número de inscritos com o limite de inscritos para liberar ou bloquear a inscrição em um campeonato.  |
| **Associação**  |  |
***
|  Nome Classe | Quadra |
| ------------- | ------------- |
| **Descrição**  |  Esta classe armazena informações sobre a quadra dos locatários  |
| **Atributos**  | Seus atributos são:  **endereco** do tipo string; **capacidade** do tipo int |
| **Métodos**  | getEndereco() responsável por retornar o endereço da quadra e getCapacidade() responsável por retornar a capacidade da quadra |
| **Associação** |  |
***
|  Nome Classe | Agendamento |
| ------------- | ------------- |
| **Descrição**  |  Esta classe armazena informações sobre o agendamento de uma quadra |
| **Atributos**  | Seus atributos são:  **data** do tipo Date ; **horario** do tipo String |
| **Métodos**  | verificarHor() responsável por verificar se existe um certo horário disponível ; gerarAgen() responsável por agendar um horário da quadra ; cancelarAgen() responsável por cancelar o agendamento |
| **Associação** |  |
***
|  Nome Classe | Pagamento |
| ------------- | ------------- |
| **Descrição**  |  Esta classe armazena informações sobre o qualquer pagamento |
| **Atributos**  | Seus atributos são:  **valor** do tipo int ; **data_vencimento** do tipo Date ; **tipo_pgt** do tipo int sendo um atributo para saber se o pagamento é um aluguel ou uma taxa |
| **Métodos**  | getDesc() responsável retornar a descrição do pagamento ; verificarPag() responsável por verificar se o pagamento foi realizado |
| **Associação**  |  |
***
|  Nome Classe | Historico |
| ------------- | ------------- |
| **Descrição**  |  Esta classe armazena informações sobre o histórico do organizador e do participante |
| **Atributos**  | Seus atributos são:   **tipo_hist** do tipo  int  responsável por saber se o histórico é de um organizador ou de um participante ;|
| **Métodos**  | verificarHist(int ator) responsável por retornar em lista todo o histórico do ator |
| **Associação**  |  |
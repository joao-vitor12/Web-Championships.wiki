## Diagrama de Classes
![image](https://github.com/joao-vitor12/Web-Championships/assets/126192314/82a37274-747e-4ba3-8a08-0d53bfe564fe)
***
## Descrição de Classes
|  Nome Classe | Locatario |
| ------------- | ------------- |
| **Descrição**  |  Esta classe armazena informações sobre o locatário  |
| **Atributos**  | Seus atributos são:  **nome_loc** do tipo string; **tel_loc** do tipo string |
| **Métodos**  | getContLoc(): responsável por retornar o contato do locatário |
| **Associação**  | **Associação binária entre as classes Locatario e Quadra**; isto significa que um locatário pode registrar no mínimo uma e no máximo muitas quadras e que uma quadra pode ser registrada por um único locatário. |
***
|  Nome Classe | Organizador |
| ------------- | ------------- |
| **Descrição**  |  Esta classe armazena informações sobre o organizador  |
| **Atributos**  | Seus atributos são:  **nome_org** do tipo string; **tel_org** do tipo string |
| **Métodos**  | getContOrg(): responsável por retornar o contato do organizador |
| **Associação**  | **Associação binária entre as classes Organizador e Campeonato**; isto significa que um organizador pode organizar no mínimo um e no máximo muitos campeonatos e que um campeonato pode ser organizado por um único organizador. **Associação binária entre as classes Organizador e Historico**; um organizador pode visualizar um único histórico, assim como, um histórico pode ser visualizado por somente um organizador.  |
***
|  Nome Classe | Participante |
| ------------- | ------------- |
| **Descrição**  |  Esta classe armazena informações sobre o participante  |
| **Atributos**  | Seus atributos são:  **nome_part** do tipo string; **tel_part** do tipo string |
| **Métodos**  | getContPart(): responsável por retornar o contato do participante |
| **Associação**  | **Associação binária entre as classes Participante e Campeonato**; isto significa que um participante pode participar de no mínimo um e no máximo muitos campeonatos e que um campeonato pode ser participado por um ou vários participantes. **Associação binária entre as classes Participante e Historico**; um participante pode visualizar um único histórico, assim como, um histórico pode ser visualizado por somente um participante. **Associação binária entre as classes Participante e Time**; um participante pode registrar um ou mais times, e um time pode ser registrado por um único participante. **Associação binária entre as classes Participante e Inscricao**; isto significa que um participante pode realizar no mínimo e no máximo uma inscrição e que uma inscrição pode ser realizada apenas por um único participante. |
***
|  Nome Classe | Inscricao |
| ------------- | ------------- |
| **Descrição**  |  Esta classe armazena informações referentes a cada inscrição realizada em um campeonato  |
| **Atributos**  | Seus atributos são:  **numero_ins** do tipo int |
| **Métodos**  | gerarIns(): gera uma inscrição a um participante; cancelaIns(): responsável por cancelar a inscrição de um participante |
| **Associação**  | **Associação binária entre as classes Participante e Inscricao**; isto significa que um participante pode realizar no mínimo e no máximo uma inscrição e que uma inscrição pode ser realizada apenas por um único participante. **Associação binária entre as classes Campeonato e Inscricao**; um campeonato pode conter no mínimo uma ou várias inscrições, como também, uma inscrição deve estar contida em um único campeonato. **Associação binária entre as classes Inscricao e Pagamento**; isto significa que uma inscrição pode gerar no mínimo e no máximo um pagamento e que um pagamento pode ser gerado por uma única inscrição. |
***
|  Nome Classe | Time |
| ------------- | ------------- |
| **Descrição**  |  Esta classe armazena informações referentes aos jogadores contidos no time de um participante  |
| **Atributos**  | Seus atributos são:  **nome_time** do tipo string; **nome_jog** do tipo string |
| **Métodos**  | getNomeTime(): responsável por retornar o nome do time; getNomeJog(): responsável por retornar o nome dos jogadores |
| **Associação**  | **Associação binária entre as classes Participante e Time**; um participante pode registrar um ou mais times, e um time pode ser registrado por um único participante. |
***
|  Nome Classe | Campeonato |
| ------------- | ------------- |
| **Descrição**  |  Esta classe armazena informações sobre os campeonatos  |
| **Atributos**  | Seus atributos são:  **nome** do tipo string; **modalidade** do tipo string; **num_ins** do tipo int; **num_max** do tipo int |
| **Métodos**  | mostraDescri(): mostra uma descrição do campeonato, contendo informações sobre o nome, modalidade e número de inscritos máximo e no momento; verificaCap(): compara o número de inscritos com o limite de inscritos para liberar ou bloquear a inscrição em um campeonato.  |
| **Associação**  | **Associação binária entre as classes Participante e Campeonato**; isto significa que um participante pode participar de no mínimo um e no máximo muitos campeonatos e que um campeonato pode ser participado por um ou vários participantes. **Associação binária entre as classes Organizador e Campeonato**; isto significa que um organizador pode organizar no mínimo um e no máximo muitos campeonatos e que um campeonato pode ser organizado por um único organizador. **Associação binária entre as classes Campeonato e Inscricao**; um campeonato pode conter no mínimo uma ou várias inscrições, como também, uma inscrição deve estar contida em um único campeonato. **Associação binária entre as classes Campeonato e Agendamento**; um campeonato pode realizar no mínimo e no máximo um agendamento, e um agendamento deve ser realizado por um único campeonato. **Associação binária entre as classes Campeonato e Quadra**; um campeonato pode acontecer no mínimo e no máximo em uma quadra, assim como, em uma quadra pode acontecer um ou mais campeonatos.    |
***
|  Nome Classe | Quadra |
| ------------- | ------------- |
| **Descrição**  |  Esta classe armazena informações sobre a quadra dos locatários  |
| **Atributos**  | Seus atributos são:  **endereco** do tipo string; **capacidade** do tipo int |
| **Métodos**  | getEndereco() responsável por retornar o endereço da quadra e getCapacidade() responsável por retornar a capacidade da quadra |
| **Associação** | **Associação binária entre as classes Campeonato e Quadra**; um campeonato pode acontecer no mínimo e no máximo em uma quadra, assim como, em uma quadra pode acontecer um ou mais campeonatos. **Associação binária entre as classes Locatario e Quadra**; isto significa que um locatário pode registrar no mínimo uma e no máximo muitas quadras e que uma quadra pode ser registrada por um único locatário. **Associação binária entre as classes Quadra e Agendamento**; isto significa que uma quadra pode possuir no mínimo um e no máximo muitos agendamentos e que um agendamentos deve possuir uma única quadra.  |
***
|  Nome Classe | Agendamento |
| ------------- | ------------- |
| **Descrição**  |  Esta classe armazena informações sobre o agendamento de uma quadra |
| **Atributos**  | Seus atributos são:  **data** do tipo Date ; **horario** do tipo String |
| **Métodos**  | verificarHor() responsável por verificar se existe um certo horário disponível ; gerarAgen() responsável por agendar um horário da quadra ; cancelarAgen() responsável por cancelar o agendamento |
| **Associação** | **Associação binária entre as classes Quadra e Agendamento**; isto significa que uma quadra pode possuir no mínimo um e no máximo muitos agendamentos e que um agendamentos deve possuir uma única quadra. **Associação binária entre as classes Agendamento e Pagamento**; isto significa que um agendamento pode gerar no mínimo e no máximo um pagamento e que um pagamento pode ser gerado por um único agendamento. |
***
|  Nome Classe | Pagamento |
| ------------- | ------------- |
| **Descrição**  |  Esta classe armazena informações sobre o qualquer pagamento |
| **Atributos**  | Seus atributos são:  **valor** do tipo int ; **data_vencimento** do tipo Date ; **tipo_pgt** do tipo int sendo um atributo para saber se o pagamento é um aluguel ou uma taxa |
| **Métodos**  | getDesc() responsável retornar a descrição do pagamento ; verificarPag() responsável por verificar se o pagamento foi realizado |
| **Associação**  | **Associação binária entre as classes Inscricao e Pagamento**; isto significa que uma inscrição pode gerar no mínimo e no máximo um pagamento e que um pagamento pode ser gerado por uma única inscrição. **Associação binária entre as classes Agendamento e Pagamento**; isto significa que um agendamento pode gerar no mínimo e no máximo um pagamento e que um pagamento pode ser gerado por um único agendamento. |
***
|  Nome Classe | Historico |
| ------------- | ------------- |
| **Descrição**  |  Esta classe armazena informações sobre o histórico do organizador e do participante |
| **Atributos**  | Seus atributos são:   **tipo_hist** do tipo  int  responsável por saber se o histórico é de um organizador ou de um participante ;|
| **Métodos**  | verificarHist(int ator) responsável por retornar em lista todo o histórico do ator |
| **Associação**  | **Associação binária entre as classes Organizador e Historico**; um organizador pode visualizar um único histórico, assim como, um histórico pode ser visualizado por somente um organizador. **Associação binária entre as classes Participante e Historico**; um participante pode visualizar um único histórico, assim como, um histórico pode ser visualizado por somente um participante. |
***
## Diagrama de Objetos
Diagrama de Objeto para representar o registro e a locação de uma quadra para a organização do campeonato.

![image](https://github.com/joao-vitor12/Web-Championships/assets/126192314/535e37ef-794e-4708-b4af-96986389bd1e)

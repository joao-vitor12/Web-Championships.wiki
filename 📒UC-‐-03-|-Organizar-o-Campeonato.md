|   | Processo 3 |
| ------------- | ------------- |
| Ator:  | Organizador  |
| Caso de Uso:  | Organizar o campeonato |
| Descrição: | O organizador registra o formato do campeonato desejado e aluga o local desejado. |
| Pré-Condições: |O sistema deve possuir uma ou mais quadras registradas. |
| Pós-Condições: |   O usuário terá seu campeonato registrado. |

# Fluxo Principal 
|  Ações do Cliente | Ações do Sistema |
| ------------- | ------------- |
| 1- O organizador requisita organizar um campeonato  | 2-O sistema requeri o formato do campeonato e a região de preferencia do cliente  |
| 3- O organizador informa a região de preferencia para seu campeonato e diz como será o formato dele   | 4-O sistema mostra as quadras disponíveis   |
| 5- O organizador seleciona uma quadra   | 6-O sistema mostra os horários disponíveis   |
| 7- O organizador seleciona o horário desejado  | 8-O sistema requisita o pagamento do cliente e da a opção de pagamento |
| 9- O organizador seleciona a forma de pagamento| 10-O sistema  realiza o pagamento e registra o campeonato do cliente |


# Fluxo Alternativo(Não existem locais para o evento)
|  Ações do Cliente | Ações do Sistema |
| ------------- | ------------- |
|  | 4-O sistema informa que não há locais disponíveis|
| 5- O organizador pode fazer uma nova requisição de campeonato passo 1 | |




# Fluxo Alternativo(O cliente não realiza o pagamento)
|  Ações do Cliente | Ações do Sistema |
| ------------- | ------------- |
|                              | 10-O sistema informa que não foi efetuado o pagamento e não registra o campeonato|
| 11-O organizador volta para a etapa 9                                  |                                         |



made by Alessandro Simões Medrano



|   | Processo 3 |
| ------------- | ------------- |
| Ator:  | Organizador  |
| Caso de Uso:  | Organiza o campeonato |
| Descrição: | O organizador registra o formato do campeonato desejado e aluga o local desejado. |
| Pré-Condições: |O usuário deve querer organizar um campeonato. |
| Pós-Condições: |   O usuário terá seu campeonato na nossa plataforma. |

# Fluxo Principal 
|  Ações do Cliente | Ações do Sistema |
| ------------- | ------------- |
| 1- O cliente requisita organizar um campeonato  | 2-O sistema requeri o formato do campeonato e a região de preferencia do cliente  |
| 3- O cliente solicita a região de presencia para seu campeonato e diz como será o formato dele   | 4-O sistema mostra aos clientes os locais e os horários disponíveis  que mais se adequam a sua requisição  |
| 5- O cliente seleciona o local desejado  | 6-O sistema requisita o pagamento do cliente |
| 7- O cliente realiza o pagamento| 8-O sistema registra o campeonato do cliente |


# Fluxo Alternativo(Não existem locais para o evento)
|  Ações do Cliente | Ações do Sistema |
| ------------- | ------------- |
| 1- O cliente requisita organizar um campeonato  | 2-O sistema requeri o formato do campeonato e a região de preferencia do cliente  |
| 3- O cliente solicita a região de presencia para seu campeonato e diz como será o formato dele   | 4-O sistema informa que não há locais disponíveis|
| 5- O cliente pode fazer uma nova solicitação|  |



# Fluxo Alternativo(O cliente não realiza o pagamento)
|  Ações do Cliente | Ações do Sistema |
| ------------- | ------------- |
| 1- O cliente requisita organizar um campeonato  | 2-O sistema requeri o formato do campeonato e a região de preferencia do cliente  |
| 3- O cliente solicita a região de presencia para seu campeonato e diz como será o formato dele   | 4-O sistema mostra aos clientes os locais e os horários disponíveis  que mais se adequam a sua requisição  |
| 5- O cliente seleciona o local desejado  | 6-O sistema requisita o pagamento do cliente |
| 7- O cliente NÃO realiza  o pagamento| 8-O sistema NÃO registra o campeonato do cliente |
|                                       | 9-O sistema requeri outra solicitação de organizar um campeonato|





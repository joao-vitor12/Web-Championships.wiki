|   | Registro de horários |
| ------------- | ------------- |
| Ator:  | Locatário  |
| Caso de Uso:  | Agendamento das quadras |
| Descrição: | O usuário informa a disponibilidade de horários da quadra. |
| Pré-Condições: | O usuário vai ter sugestões de dias e horários para registrar no sistema. |
| Pós-Condições: | O usuário envia para o negócio, e depois envia para o sistema. |

## Fluxo Principal
| Locatário | Sistema |
| ------------- | ------------- |
| 1 - Informa o o dia e a hora.  | 2 - Faz a verificação das informações. |
| 3 - Recebi o retorno do sistema.  | 4 - O sistema pega as informações e sincroniza com anúncio da quadra. |
| 5 - O usuário pode editar a data caso queira.  | 6 - O sistema disponibiliza as informações para os clientes que queiram alugar a quadra. |

## Fluxo Alternativo
| Locatário | Sistema |
| ------------- | ------------- |
| 1 - Pode acontecer de que o usuário queria pode mudar a data ou a hora.  | 2 - A data a hora pode não entrar nos dias uteis do negócio, o sistema pede para editar a data ou a hora. |

## Fluxo Exceção
| Locatário | Sistema |
| ------------- | ------------- |
| 1 - Pode haver alguma informação pendente. | 2 - O sistema retorna e pede para completar a informação. |
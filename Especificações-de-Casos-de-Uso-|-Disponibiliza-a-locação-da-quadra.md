|   | Anúncio de Quadra |
| ------------- | ------------- |
| Ator:  | Locatário  |
| Caso de Uso:  | Locação da quadra |
| Descrição: | O usuário realiza o registro da quadra em relação a disponibilidade de horários. |
| Pré-Condições: | O usuário no menu já pode visualizar outros locais que já foram cadastrados, dessa maneira o usuário pode ver exemplos para fazer seu anúncio. |
| Pós-Condições: | O negócio recebi as informações, e depois envia para o sistema. | 

|   | Agendamento de Quadra | 
| ------------- | ------------- |
| Ator:  | Locatário  |
| Caso de Uso:  | Acesso aos horários agendados |
| Descrição: | O usuário é capaz de acessar os horários que houve agendamento em sua quadra. |
| Pré-Condições: | O usuário pode ver sugestões de data e hora, dias com mais fluxo ou menos. |
| Pós-Condições: | O negócio recebi as informações, e depois envia para o sistema.  | 

## Fluxo Principal
| Participante | Sistema |
| ------------- | ------------- |
| 1 - Informa o localização da quadra e dias e horários disponíveis.  | 2 - Faz a verificação das informações. |
| 3 - Começa a fazer o anúncio sobre a quadra.  | 4 - O anunciante pode detalhar mais sobre a quadra. |
| 5 - Envia os dados.  | 6 - O sistema realiza o agendamento e faz anúncio da quadra. |

## Fluxo Alternativo
| Participante | Sistema |
| ------------- | ------------- |
| 1 - O dia que o usuário informou pode não estar de acordo com o dias de funcionamento do negócio.  | 2 - Pede para informar outro dia ou horário. |

## Fluxo Exceção
| Participante | Sistema |
| ------------- | ------------- |
| 1 - Pode haver alguma informação pendente. | 2 - O sistema retorna e pede para completar a informação. |


|   | Anúncio de Quadra |
| ------------- | ------------- |
| Ator:  | Locatário  |
| Caso de Uso:  | Locação da quadra |
| Descrição: | O usuário realiza o registro da quadra em relação a disponibilidade de horários. |
| Pré-Condições: | O usuário no menu já pode visualizar outros locais que já foram cadastrados, dessa maneira o usuário pode ver exemplos para fazer seu anúncio. |
| Pós-Condições: | O negócio recebi as informações, e depois envia para o sistema. | 

## Fluxo Principal
| Locatário | Sistema |
| ------------- | ------------- |
| 1 - Informa o localização.  | 2 - Faz a verificação das informações. |
| 3 - Começa a fazer o anúncio sobre a quadra.  | 4 - O sistema oferece opções de detalhar mais sobre a quadra. |
| 5 - Envia os dados.  | 6 - O sistema realiza o agendamento e faz anúncio da quadra. |

## Fluxo Alternativo
| Locatário | Sistema |
| ------------- | ------------- |
| 1 - Pode haver algum tipo de reforma na região que pode dificultar o caminho para a quadra.  | 2 - Dependendo da situação o sistema pode rejeitar a localização. |

## Fluxo Exceção
| Locatário | Sistema |
| ------------- | ------------- |
| 1 - Pode haver alguma informação pendente. | 2 - O sistema retorna e pede para completar a informação. |


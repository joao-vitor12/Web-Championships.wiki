|   | Realiza a Inscrição no Campeonato |
| ------------- | ------------- |
| Ator:  | Participante  |
| Caso de Uso:  | Realiza a inscrição no campeonato |
| Descrição:  | O participante realiza a inscrição no campeonato que deseja participar. |
| Pré-Condições: | Deve possuir ao menos um campeonato disponível no sistema para inscrição.  |
| Pós-Condições: | O usuário obtém inscrição concluída para o campeonato.  |
***
## Fluxo Principal
| Participante | Sistema |
| ------------- | ------------- |
| 1 - O participante requisita participar em um campeonato.  | 2 - O sistema requeri dados do campeonato quanto ao desejo do usuário. |
| 3 - O participante preenche as informações de endereço e modalidade desejada para o campeonato.  | 4 - O sistema analisa os dados solicitados e mostra campeonatos desejados. |
| 5 - O participante seleciona um campeonato.  | 6 - O sistema solicita o preenchimento de dados da equipe. |
| 7 - O participante realiza o preenchimento.  | 8 - O sistema solicita o pagamento da taxa de inscrição do campeonato. |
| 9 - O participante seleciona o modo de pagamento.  | 10 - O sistema realiza o pagamento e conclui a inscrição do cliente no campeonato. |
***
## Fluxo Alternativo - Localização e/ou Modalidade
| Participante | Sistema |
| ------------- | ------------- |
|     | 4 - O sistema analisa os dados solicitados e informa que não há campeonatos disponíveis para a localização e/ou modalidade.  |
| 5 - O participante retorna para a etapa 3.  |      |
***
## Fluxo Alternativo - Pagamento
| Participante | Sistema |
| ------------- | ------------- |
|     | 10 - O sistema informa que não ocorreu o pagamento e não conclui a inscrição do usuário. |
| 11 - O participante retorna para a etapa 9.  |      |

Feito por João Vitor Simões Mendes
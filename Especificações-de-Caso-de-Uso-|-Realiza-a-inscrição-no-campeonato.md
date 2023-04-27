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
| 3 - O participante preenche as informações em relação ao endereço e modalidade de preferências para o campeonato.  | 4 - O sistema analisa os dados solicitados e mostra campeonatos de acordo com a vontade do participante. |
| 5 - O participante realiza o preenchimento de dados da equipe.  | 6 - O sistema solicita o pagamento da taxa de inscrição para concluir a inscrição do usuário no campeonato. |
| 7 - O participante realiza o pagamento e aguarda a aprovação.  | 8 - O sistema conclui a inscrição do cliente no campeonato. |
***
## Fluxo Alternativo - Localização e/ou Modalidade
| Participante | Sistema |
| ------------- | ------------- |
|     | 4 - O sistema analisa os dados solicitados e informa que não há campeonatos disponíveis devido a localização e/ou modalidade.  |
| 5 - O participante retorna para a etapa 1.  |      |
***
## Fluxo Alternativo - Pagamento
| Participante | Sistema |
| ------------- | ------------- |
|     | 8 - O sistema informa que não ocorreu o pagamento e não conclui a inscrição do usuário. |
| 9 - O participante retorna para a etapa 1.  |      |
|   | Inscrição no Campeonato |
| ------------- | ------------- |
| Ator:  | Participante  |
| Caso de Uso:  | Inscrição no campeonato |
| Descrição:  | O participante realiza a inscrição no campeonato que deseja participar. |
| Pré-Condições: | O usuário deve possuir o interesse de participar em um campeonato .  |
| Pós-Condições: | O usuário obtém inscrição concluída para o campeonato.  |
***
## Fluxo Principal
| Participante | Sistema |
| ------------- | ------------- |
| 1 - Requisita participar em um campeonato.  | 2 - Requeri dados do campeonato quanto ao desejo do usuário. |
| 3 - Preenche as informações em relação ao endereço e modalidade de preferências para o campeonato.  | 4 - Analisa os dados solicitados e mostra campeonatos de acordo com a vontade do participante. |
| 5 - Inicia o processo de inscrição no campeonato, com o preenchimento solicitado.  | 6 - Solicita o pagamento da taxa de inscrição para concluir a inscrição do usuário no campeonato. |
| 7 - Realiza o pagamento e aguarda a aprovação.  | 8 - O sistema conclui a inscrição do cliente no campeonato. |
***
## Fluxo Alternativo - Localização e/ou Modalidade
| Participante | Sistema |
| ------------- | ------------- |
| 1 - Requisita participar em um campeonato.  | 2 - Requeri dados do campeonato quanto ao desejo do usuário. |
| 3 - Preenche as informações em relação ao endereço e modalidade de preferências para o campeonato.  | 4 - Analisa os dados solicitados e informa que não há campeonatos disponíveis devido a localização e/ou modalidade.  |
| 5 - Retorna para a etapa 1.  |      |
***
## Fluxo Alternativo - Pagamento
| Participante | Sistema |
| ------------- | ------------- |
| 1 - Requisita participar em um campeonato.  | 2 - Requeri dados do campeonato quanto ao desejo do usuário. |
| 3 - Preenche as informações em relação ao endereço e modalidade de preferências para o campeonato.  | 4 - Analisa os dados solicitados e mostra campeonatos de acordo com a vontade do participante. |
| 5 - Inicia o processo de inscrição no campeonato, com o preenchimento solicitado.  | 6 - Solicita o pagamento da taxa de inscrição para concluir a inscrição do usuário no campeonato. |
| 7 - NÃO realiza o pagamento dentro do prazo.  | 8 - O sistema informa que não ocorreu o pagamento e não conclui a inscrição do usuário. |
| 9 - Retorna para a etapa 1.  |      |
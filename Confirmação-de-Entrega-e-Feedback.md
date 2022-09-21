|  | Entrega do Frete |
| ------------------- | ------------------- |
| Caso de Uso | Confirmação de Entrega e Feedback. |
| Sumário | O cliente recebe uma notificação pedindo para confirmar a finalização da entrega, o pedido deve ser encerrado e uma tela de feedback obrigatório é mostrada. |
| Atores | Caminhoneiro e Cliente. |
| Atores | Cliente. |
| Pré-condições | O caminhoneiro deve ter realizado a entrega do pedido na plataforma. |
| Pós-condições | O pedido será encerrado. |

### Fluxo Principal
|   Cliente   |  Caminhoneiro  |    Plataforma    |
| :---         |     :---      |          :--- |
| 1 - Recebe a notificação da finalização da entrega do pedido e confirma que a entrega foi de fato realizada. | 2 - Recebe o valor restante da entrega e aumenta o número de entregas realizadas visíveis no seu perfil. | 3 - Encerra o pedido e mostra da tela de feedback para ambos os envolvidos.  |
|   Cliente   |    Plataforma    |
| :---        |          :--- |
| 1 - Recebe a notificação da finalização da entrega do pedido e confirma que a entrega foi de fato realizada assinando o termo de entrega.| 2 - Encerra o pedido e mostra da tela de feedback para ambos os envolvidos.  |

### Fluxo Alternativo
Caso algo o caminhoneiro confirme a finalização da entrega sem, de fato, ter entregado o pedido.
Caso o caminhoneiro confirme a finalização da entrega sem, de fato, ter entregado o pedido.

|   Cliente   |  Caminhoneiro  |    Plataforma    |
| :---         |     :---      |          :--- |
| 1 - Recebe a notificação da finalização da entrega do pedido e recusa que a entrega foi de fato realizada. | 2 - Caminhoneiro fica impossibilitado de realizar outras viagens. | 3 - Suporte da plataforma é acionado |
|   Cliente   |  Plataforma    |
| :---         |  :--- |
| 1 - Recebe a notificação da finalização da entrega do pedido e recusa que a entrega foi de fato realizada. | 2 - Suporte da plataforma é acionado |
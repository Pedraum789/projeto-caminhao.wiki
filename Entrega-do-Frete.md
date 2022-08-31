|  | Entrega do Frete |
| ------------------- | ------------------- |
| Caso de Uso | Entrega do pedido pelo caminhoneiro. |
| Sumário | O caminhoneiro realiza a entrega do pedido cadastrado no local desejado e o cliente recebe uma notificação pedindo para confirmar a finalização da entrega. |
| Atores | Caminhoneiro e Cliente. |
| Pré-condições | O caminhoneiro deve ter chegado ao local cadastrado no pedido. |
| Pós-condições | O pedido será encerrado. |

### Fluxo Principal
|   Cliente   |  Caminhoneiro  |    Plataforma    |
| :---         |     :---      |          :--- |
| - |1 - Caminhoneiro realiza o desembarque da carga no local especificado e finaliza a entrega pela plataforma.|2 - Envia uma notificação para o cliente pedindo a confirmação que o pedido foi de fato entregue. |
| 3 - Confirma que a entrega foi de fato realizada. | 4 - Recebe o valor restante da entrega e aumenta o número de entregas realizadas visíveis no seu perfil. | 5 - Encerra o pedido.  |

### Fluxo Alternativo
Caso algo o caminhoneiro confirme a finalização da entrega sem, de fato, ter entregado o pedido.

|   Cliente   |  Caminhoneiro  |    Plataforma    |
| :---         |     :---      |          :--- |
| - |1 - Caminhoneiro confirma o carregamento do caminhão.|2 - Envia e-mail de confirmação do carregamento ao cliente. |
| 3 - Cliente recusa que carga tenha sido entregue | 4 - Caminhoneiro fica impossibilitado de realizar outras viagens. | 5 - Suporte da plataforma é acionado |
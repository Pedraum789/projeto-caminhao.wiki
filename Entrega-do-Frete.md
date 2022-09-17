|  | Entrega do Frete |
| ------------------- | ------------------- |
| Caso de Uso | Entrega do pedido pelo caminhoneiro. |
| Sumário | O caminhoneiro realiza a entrega do pedido cadastrado no local desejado. |
| Atores | Caminhoneiro. |
| Pré-condições | O caminhoneiro deve ter uma viagem em andamento. |
| Pós-condições | Uma notificação de confirmação de entrega será enviada para o cliente. |

### Fluxo Principal
|  Caminhoneiro  |    Plataforma    |
|     :---      |          :--- |
|1 - Caminhoneiro realiza o desembarque da carga no local especificado e finaliza a entrega pela plataforma enviando um termo de confirmação assinado pelo destinatário.|2 - Avalia o termo enviado e confirma a finalização do frete para o cliente, liberando o pagamento para o caminhoneiro. |

### Fluxo Alternativo
|  Caminhoneiro  |    Plataforma    |
|     :---      |          :--- |
|1 - Caminhoneiro realiza o desembarque da carga no local especificado e finaliza a entrega pela plataforma não enviando um termo de confirmação assinado pelo destinatário.|2 - Avalia a situação, notifica discrepância para o caminhoneiro e bloqueando o pagamento. |

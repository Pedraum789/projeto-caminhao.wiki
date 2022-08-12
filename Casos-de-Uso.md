## Casos de Uso

![Diagrama sem nome drawio](https://user-images.githubusercontent.com/91508134/184339845-5a930eac-a2a4-4c41-841f-03ec5adc0321.png)

| Atores do Sistema                                                                                              |
| -------------------------------------------------------------------------------------------------------------- |
| 1. Cliente: Usuário que usará o sistema para cadastrar o frete e fazer a requisição de uma entrega.            |  
| 2. Caminhoneiro: Usuários que cadastram o caminhão e relializam a entrega dos pedidos.                         |  
  



|  | Processo 1         |
| ----------- | ---------------------- |
| Ator:       | Cliente / Caminhoneiro |
| Caso de Uso:| Cadastro               | 
| Descrição:  | O usuário realiza o cadastro das suas informações, dados do motorista e do caminhão no caso do caminhoneiro e inforamções pessoais e bancárias no caso do cliente.  |

|  | Processo 2         |
| ----------- | ------------------ |
| Ator:       | Cliente            |
| Caso de Uso:| Cadastro de frete  | 
| Descrição:  | O cliente realiza o cadastro do frete, item que deseja que seja entregado em uma certa localidade. |

|  | Processo 3         |
| ----------- | --------------------------------------------- |
| Ator:       | Cliente / Caminhoneiro                        |
| Caso de Uso:| Consulta fretes disponíveis e escolhe o frete | 
| Descrição:  | O cliente consulta os fretes disponíveis para cada caminhão e faz a escolha daquele que será mais adequado para seu pedido. |

|  | Processo 4               |
| ----------- | ------------------------ |
| Ator:       | Cliente                  |
| Caso de Uso:| Aprovação e Pagamento    | 
| Descrição:  | O cliente aprova o caminhão e efetua o pagamento do pedido. |

|  | Processo 5               |
| ----------- | ------------------------ |
| Ator:       | Caminhoheiro             |
| Caso de Uso:| Confirmação e Retirada   | 
| Descrição:  | O caminhoneiro efetua a confirmação do pedido e realiza a retirada do item da requisição. |

|  | Processo 6               |
| ----------- | ------------------------ |
| Ator:       | Caminhoheiro             |
| Caso de Uso:| Entrega do frete         | 
| Descrição:  | O caminhoneiro efetua a entrega do frete. |

|  | Processo 7               |
| ----------- | ------------------------ |
| Ator:       | Caminhoheiro             |
| Caso de Uso:| Confirmação de entrega e Feedback         | 
| Descrição:  | Após a entrega do frete e a confirmação que o pedido foi entregue, o cliente avalia o serviço recebido e o caminhoneiro avalia a recepção do cliente. |
### Nome: Pedro Henrique Braga
### R.A: 22.120.064-5

***

|  | Escolha do Frete |
| ------------------- | ------------------- |
| Caso de Uso | Análise do pedido recebido e confirmação de interesse. |
| Sumário | O caminhoneiro recebe o pedido e o confirma disponibilidade para realizar o transporte. |
| Atores | Caminhoneiro  |
| Pré-condições | O caminhoneiro deve possuir cadastro em nossa plataforma e possuir pelo menos um veículo relacionado a ele cadastrado. |
| Pós-condições | O caminhoneiro será notificado e o pedido adicionado ao painel "Pedidos Agendados" para ser acessado pelo caminhoneiro por meio da nossa plataforma. |

### Fluxo Principal
| Caminhoneiro | Plataforma |
| ------------------- | ------------------- |
| 1 - Recebe a notificação do pedido, com todas as informações necessárias, do cliente e confirma disponibilidade | 2 - Plataforma processa confirmação.|
| 3 - Seleciona o veículo que será utilizado para a realização da entrega do pedido. |  4 - Plataforma válida o veículo e notifica cliente com as informações do caminhoneiro e o veículo que será utilizado para realizar a entrega do pedido. |


### Fluxo Alternativo
Caso o módulo do veículo seja diferente do solicitado pelo cliente. Exemplo: O Cliente solicita um veículo com carroceria aberta e o caminhoneiro seleciona que irá realizar o frete com um caminhão tanque.
|   Cliente   |  Caminhoneiro  |    Plataforma    |
| :---         |     :---      |          :--- |
| - |1- Realiza a consulta dos fretes cadastrados em "Fretes Disponíveis".|2- Disponibiliza, em uma tela, os fretes cadastrados pelos Clientes. |
| - | 3- Seleciona o frete desejado | 4- Disponibiliza mais informações do frete|
| - |5- Confirma a escolha do frete e seleciona o veículo que irá utilizar para realizar o frete| 6- Valida informações do veículo e notifica o caminhoneiro que o veículo não se enquadra no tipo de veículo solicitado pelo cliente, solicitando que o caminhoneiro selecione outro frete disponível. |
| -  | 7- Retorna a tela dos fretes disponíveis para selecionar outro serviço a ser realizado. | - |

### Fluxo Alternativo
Caso o cliente cancele o frete ou recuse o veículo cadastrado pelo caminhoneiro, ou recuse o perfil do caminhoneiro que aceitou realizar o frete.

|   Cliente   |  Caminhoneiro  |    Plataforma    |
| :---         |     :---      |          :--- |
| - |1- Realiza a consulta dos fretes cadastrados em "Fretes Disponíveis".|2- Disponibiliza, em uma tela, os fretes cadastrados pelos Clientes. |
| - | 3- Seleciona o frete desejado | 4- Disponibiliza mais informações do frete|
| - |5- Confirma a escolha do frete e seleciona o veículo que irá utilizar para realizar o frete| 6- Valida informações do veículo e notifica o cliente com informações do caminhoneiro, e do veículo, que irá realizar o frete  |
|7- Recebe a notificação e cancela o frete ou recusa o veículo ou o caminhoneiro por critérios próprios. | - | 8- Notifica o caminhoneiro sobre a decisão do cliente e solicita ao caminhoneiro que selecione outro frete disponível.|
| -  | 9- Recebe a notificação e retorna a tela dos fretes disponíveis para selecionar outro serviço a ser realizado.  | - |

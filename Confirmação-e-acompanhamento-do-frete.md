### Nome: Gustavo Velecico
### R.A: 22.120.044-7

***

|  |  Confirmação e acompanhamento do frete |
| ------------------- | ------------------- |
| Caso de Uso | Realizar a confirmação da retirada da carga, e acompanhar o frete.|
| Sumário | O caminhoneiro realiza a confirmação que retirou a carga, cliente confirma solicitação e acompanha o deslocamento da carga |
| Atores | Primário: Cliente <br/> Secundário: Caminhoneiro e Plataforma |
| Pré-condições | O caminhoneiro já deve ter escolhido o frete e ter carregado o mesmo no caminhão. |
| Pós-condições | O caminhoneiro será notificado e que o cliente confirmou a retirada da carga, após disso o frete poderá ser acompanhado pelo cliente. |

### Fluxo Principal

|   Cliente   |  Caminhoneiro  |    Plataforma    |
| :---         |     :---      |          :--- |
| - |1- Caminhoneiro confirma o carregamento do caminhão.|2- Envia e-mail de confirmação do csrregamento ao cliente. |
| 3- Confirma que o caminhão foi carregado | 4- Inicia a viagem ao destino de entrega | 5- Libera pagina para cliente acessar |
| 6- Acompanha o trajeto do caminhoneiro |7- Chega ao destino e confirma entrega| 8- Valida se entrega foi realmente feita  |
|9- Recebe confirmação que entrga foi realizada | - |  - |



### Fluxo Alternativo
Caso algo ocorra com o caminhoneiro e ele não carregou a carga, porém mesmo assim ele pediu .

|   Cliente   |  Caminhoneiro  |    Plataforma    |
| :---         |     :---      |          :--- |
| - |1- Caminhoneiro confirma o carregamento do caminhão.|2- Envia e-mail de confirmação do csrregamento ao cliente. |
| 3- Cliente recusa que carga tenha sido carregada | 4- Caminhoneiro fica impossibilitado de continuar viagem | 6- Suporte da plataforma é acionado |


### Fluxo Alternativo
Caso ocorra algum imprevisto durante o frete.

|   Cliente   |  Caminhoneiro  |    Plataforma    |
| :---         |     :---      |          :--- |
| - |1- Caminhoneiro confirma o carregamento do caminhão.|2- Envia e-mail de confirmação do csrregamento ao cliente. |
| 3- Confirma que o caminhão foi carregado | 4- Inicia a viagem ao destino de entrega | 5- Libera pagina para cliente acessar |
| 6- Acompanha o trajeto do caminhoneiro |7- Imprevisto acontece durante a viage| 8- Aciona serviços de emergencia  |
|9- Recebe alerta sobre o ocorrido | - |  - |

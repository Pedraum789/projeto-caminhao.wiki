## Classe Cliente

| Atributos  |  Descrição  |
| ------------------- | ------------------- |
|  **cd_cliente** |  Código ID do cliente |
|  nm_cliente |  Nome completo do cliente |
|  cpf_cliente |  Número do cadastro de pessoa física do cliente |
|  dt_nascimento |  Data de nascimento do cliente |
|  endereco |  Endereço do cliente |
|  email_cliente |  E-mail do cliente |
|  tel_cliente |  Telefone do cliente |
|  rede_social_cliente |  Rede social do cliente |
|  dt_cadastro |  Data do cadastro do cliente |


## Classe Caminhoneiro

| Atributos  |  Descrição  |
| ------------------- | ------------------- |
|  **cd_caminhoneiro**|  Código ID do caminhoneiro|
|  nm_caminhoneiro|  Nome completo do caminhoneiro |
|  cpf_caminhoneiro|  Número do cadastro de pessoa física do caminhoneiro|
|  dt_caminhoneiro |  Data de nascimento do caminhoneiro |
|  endereco_caminhoneiro |  Endereço do caminhoneiro |
|  email_caminhoneiro |  E-mail do caminhoneiro |
|  cnh_caminhoneiro |  Carteira de motorista do caminhoneiro |
|  cat_cnh_caminhoneiro |  Categoria da carteira de motorista do caminhoneiro|
|  tel_cliente |  Telefone do caminhoneiro |
|  dt_cadastro |  Data do cadastro do caminhoneiro|

## Classe Caminhão

| Atributos  |  Descrição  |
| ------------------- | ------------------- |
|  **cd_caminhao**|  Código ID do caminhão |
|  _cd_caminhoneiro_ |  Código ID do caminhoneiro |
|  placa_caminhao|  Placa do caminhão |
|  cat_caminhao|  Categoria do caminhão |
|  cor_caminhao |  Cor do caminhão|
|  eix_caminhao |  Numero de eixos do caminhão |
|  mod_caminhao |  Tipo do módulo do caminhão|
|  vol_caminhao |  Volume máximo (m³) do caminhão |
|  cap_caminhao |  Capacidade máxima (t) do caminhão|



## Classe Frete

| Atributos  |  Descrição  |
| ------------------- | ------------------- |
|  **cd_frete** |  Código do frete |
|  _cd_cliente_ |  Código do frete |
|  _cd_caminhoneiro_ |  Código do frete |
|  horario_frete |  Horário que o frete estará disponível |
|  endereco |  Célula de conteúdo |
|  bairro |  Célula de conteúdo |
|  referencia |  Célula de conteúdo |
|  dt_entrega |  Célula de conteúdo |
|  dt_cadastro |  Célula de conteúdo |
|  valor |  Célula de conteúdo |
|  dt_pagamento |  Célula de conteúdo |


## Classe Histórico de pagamento

| Atributos  |  Descrição  |
| ------------------- | ------------------- |
|  **cd_pagamento** |  Célula de conteúdo |
|  _cd_cliente_ |  Célula de conteúdo |
|  _cd_caminhoneiro_ |  Célula de conteúdo |
|  _cd_frete_ |  Célula de conteúdo |
|  valor |  Célula de conteúdo |
|  dt_pagamento |  Célula de conteúdo |


## Classe Ocorrências

| Atributos  |  Descrição  |
| ------------------- | ------------------- |
|  **cd_ocorrencia** |  Célula de conteúdo |
|  _cd_usuario_ |  Célula de conteúdo |
|  descricao |  Célula de conteúdo |
|  telefone |  Célula de conteúdo |


## Classe Avaliações do serviço

| Atributos  |  Descrição  |
| ------------------- | ------------------- |
|  **cd_avaliacao** |  Célula de conteúdo |
|  _cd_cliente_ |  Célula de conteúdo |
|  _cd_caminhoneiro_ |  Célula de conteúdo |
|  num_estrelas |  Célula de conteúdo |
|  descricao |  Célula de conteúdo |


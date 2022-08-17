### Nome: Pedro Henrique Guilherme Sanchez
### R.A: 22120069-4

***

|  |  Cadastro do frete |
| ------------------- | ------------------- |
| Caso de Uso | Fazer o cadastro do frete |
| Sumário | Cliente cadastra o frete para caminhoneiros executarem |
| Atores | Cliente e Plataforma |
| Pré-condições | O usuário já deve ter cadastro em nossa plataforma |
| Pós-condições | Terá um frete cadastrado em nosso sistema |

## Fluxo Principal

| Ações do Cliente | Ações do sistema |
| ------------------- | ------------------- |
| 1- Cliente solicita o cadastro do frete | 2- Plataforma mostra a tela de cadastro |
| 3- Cliente cadastra o endereço da localização e de entrega da mercadoria  | 4- Plataforma verifica se o endereço está correto |
| 5- Cliente cadastra a mercadoria (Tipo do produto, volume, peso) | 6- Plataforma verifica se o tipo dos dados estão corretos |
| 7 - Cliente confirma as informações cadastradas | 8 - Plataforma confirma o registro do frete e avisa o envio para análise. |


## Fluxo Alternativo (Erro no cadastro)

| Ações do Cliente | Ações do sistema |
| ------------------- | ------------------- |
| 1- Cliente solicita o cadastro do frete | 2- Plataforma mostra a tela de cadastro |
| 3- Cliente cadastra informações incorretas  | 4- Plataforma verifica se informações retornando um erro com especificações |
| 5- Cliente pode ajustar as informações na hora ou recadastrar o frete | 6- Plataforma faz a verificação dos dados novamente |

 **OBS**: O erro que irá aparecer para o **cliente** depende do campo do cadastro, pode ocorrer para:
* Endereço da localização e de entrega da mercadoria
* Mercadoria (Tipo do produto, volume, peso)
* Prazo de entrega
* Preço do frete

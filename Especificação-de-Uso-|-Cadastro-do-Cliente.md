|  |  Cadastro do cliente |
| ------------------- | ------------------- |
| Caso de Uso | Fazer o cadastro do cliente no aplicativo|
| Sumário | Cliente realiza o cadastro para obter acesso a aplicação |
| Atores | Cliente |
| Pré-condições | O interessado deve possuir um e-mail válido e telefone |
| Pós-condições | Terá um acesso de usuário na aplicação  |

## Fluxo Principal

| Ações do Cliente | Ações da plataforma |
| ------------------- | ------------------- |
| 1 - Cliente insere dados cadastrais | 2 - Plataforma análisa dados e envia uma confirmação de cadastro para o e-mail do cliente|
| 3 - Cliente verifica e-mail enviado pela equipe para confirmar cadastro  | 4 - Plataforma confirma a verificação e dá acesso para uso  |

## Fluxo Alternativo (Erro no cadastro)

| Ações do Cliente | Ações do sistema |
| ------------------- | ------------------- |
| 1 - Cliente insere dados cadastrais errados | 2 - Plataforma verifica se informações retornando um erro com especificações|
| 3 - Cliente pode ajustar as informações na hora ou recadastrar o frete | 4 - Plataforma faz a verificação dos dados novamente |

 **OBS**: O erro que irá aparecer para o **cliente** depende do campo do cadastro, pode ocorrer para:
* Telefone
* E-mail
* Senha
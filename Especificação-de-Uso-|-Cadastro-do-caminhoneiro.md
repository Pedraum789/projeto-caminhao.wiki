### Nome: Gustavo Velecico
### R.A: 22120044-7

***

|  |  Cadastro do caminhoneiro |
| ------------------- | ------------------- |
| Caso de Uso | Fazer o cadastro do caminhoneiro no aplicativo|
| Sumário | Transportador realiza o cadastro para obter acesso a aplicação |
| Atores | Caminhoneiro e Plataforma |
| Pré-condições | O interessado deve possuir um CNH, veiculo, endereço, e-mail valido |
| Pós-condições | Terá um acesso de transportador na aplicação  |

## Fluxo Principal

| Ações do Cliente | Ações da plataforma |
| ------------------- | ------------------- |
| 1- Cliente insere dados cadastrais | 2- Plataforma analisa dados e envia a clientes |
| 3- Cliente verifica e-mail enviado pela equipe para confirmar cadastro  | 4- Plataforma libera acesso ao usuario |



## Fluxo Alternativo (Erro no cadastro)

| Ações do Cliente | Ações do sistema |
| ------------------- | ------------------- |
| 1- Cliente insere dados cadastrais errados | 2- Plataforma analisa dados errados e nega acesso a plataforma e envia e-mail |
| 3- Cliente recebe e-mail informando que o acesso foi negado | 4- Plataforma libera após um tempo o cadastro ao mesmo usuario |
| 5- Cliente re-envia dados | 6- Plataforma faz a verificação dos dados novamente |

 **OBS**: O acesso será negado se o **caminhoneiro** inserir os dados errados ou falsos de:
* CNH
* Endereço
* E-mail
* Preço do frete
* CPF
* Data de nascimento

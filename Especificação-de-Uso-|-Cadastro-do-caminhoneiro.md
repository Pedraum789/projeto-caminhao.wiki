### Nome: Gustavo Velecico
### R.A: 22120044-7

***

|  |  Cadastro do caminhoneiro |
| ------------------- | ------------------- |
| Caso de Uso | Fazer o cadastro do caminhoneiro no aplicativo|
| Sumário | Transportador realiza o cadastro para obter acesso a aplicação |
| Atores | Caminhoneiro |
| Pré-condições | O interessado deve possuir um RG, CNH, número de telefone, veículo, endereço, e-mail válido e atestado de antecedente|
| Pós-condições | Terá um acesso de transportador na aplicação  |

## Fluxo Principal

| Ações do Cliente | Ações da plataforma |
| ------------------- | ------------------- |
| 1 - Caminhoneiro insere dados cadastrais | 2 - Plataforma análisa dados e envia uma confirmação de cadastro para o e-mail do caminhoneiro|
| 3 - Cliente verifica e-mail enviado pela equipe para confirmar cadastro  | 4 - Plataforma confirma a verificação e avisa que os dados serão enviados para análise   |
| - | 5 - Plataforma envia um e-mail para o caminhoneiro avisando da liberação do cadastro. | 



## Fluxo Alternativo (Erro no cadastro)

| Ações do Cliente | Ações do sistema |
| ------------------- | ------------------- |
| 1 - Cliente insere dados cadastrais errados | 2 - Plataforma análisa dados errados, nega acesso a plataforma e envia e-mail sobre o ocorrido|
| 3 - Cliente recebe e-mail informando que o acesso foi negado | 4 - Plataforma libera após um tempo o cadastro ao mesmo usuário |
| 5 - Cliente acessa novamente a plataforma e re-envia dados | 6 - Plataforma faz a verificação dos dados novamente |

 **OBS**: O acesso será negado se o **caminhoneiro** inserir os dados errados ou falsos de:
* CNH
* RG
* Endereço
* E-mail
* CPF
* Data de nascimento
* Atestado de Antecedente
* Senha

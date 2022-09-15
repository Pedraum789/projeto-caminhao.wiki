|  |  Cadastro do caminhão |
| ------------------- | ------------------- |
| Caso de Uso | Fazer o cadastro do caminhão no aplicativo. |
| Sumário | Transportador realiza o cadastro do veículo para atender os pedidos. |
| Atores | Caminhoneiro |
| Pré-condições | O interessado deve possuir um cadastro e estar logado. |
| Pós-condições | Poderá escolher um veículo para realizar as entregas.  |

## Fluxo Principal

| Ações do Caminhoneiro | Ações da plataforma |
| ------------------- | ------------------- |
| 1 - Caminhoneiro insere dados do veículo | 2 - Plataforma analisa os dados do veículo e envia um email de confirmação do cadastro do veículo |
| 3 - Cliente verifica e-mail enviado pela equipe para confirmar cadastro  | 4 - Plataforma confirma a verificação e disponibiliza a utilização do veículo para as entregas |

## Fluxo Alternativo (Veículo com Restrição)

| Ações do Caminhoneiro | Ações do sistema |
| ------------------- | ------------------- |
| 1 - Caminhoneiro insere dados do veículo | 2 - Plataforma analisa dados do veículo, confirma restrição do veículo e notifica a impossibilidade do cadastro do veículo.  |


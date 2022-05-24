### Nome: Pedro Henrique Guilherme Sanchez
### R.A: 22120069-4

***

## Pré-condições | O usuário já deve ter cadastro em nossa plataforma

1. Usuário vai instalar o app e abrir pela primeira vez **([prototipo](https://github.com/Pedraum789/projeto-caminhao/wiki/Cadastro-Cliente#tela---ao-abrir-o-app) )**
2. Usuário vai colocar as informações pessoais para o cadastro **([prototipo](https://github.com/Pedraum789/projeto-caminhao/wiki/Cadastro-Cliente#informa%C3%A7%C3%B5es-pessoais-do-cliente))**
3. Usuário foi cadastrado com sucesso **([prototipo](https://github.com/Pedraum789/projeto-caminhao/wiki/Cadastro-Cliente#tela---cadastrado))**

## Fluxo Principal

1. Cliente solicita o cadastro do frete **([prototipo](https://github.com/Pedraum789/projeto-caminhao/wiki/Painel-do-Cliente#painel-do-cliente))**
2. Plataforma mostra a tela de cadastro
3. Cliente cadastra o endereço da localização e de entrega da mercadoria
4. Plataforma verifica se o endereço está correto
5. Cliente cadastra a mercadoria (Tipo do produto, volume, peso)
6. Plataforma verifica se a mercadoria se enquandra com as políticas
7. Cliente cadastra o prazo de entrega
8. Plataforma verifica se é possível entregar no prazo
9. Cliente cadastra o preço do frete
10. Plataforma cadastra o valor
11. Cliente confirma as informações cadastradas
12. Plataforma indica se o frete foi registrado com uma página
12. Cliente confirma o que foi indicado para a plataforma
#### (2 a 12) - (([prototipo](https://github.com/Pedraum789/projeto-caminhao/wiki/Cadastro-do-Frete#tela)))
13. Plataforma envia o cadastro do frete para a tela de escolha dos fretes para os caminhoneiros **([prototipo](https://github.com/Pedraum789/projeto-caminhao/wiki/Escolha-do-frete-(caminhoneiro)#tela---escolha-do-frete))**

## Pós-condições | Terá um frete cadastrado em nosso sistema

1. Caminhoneiro vê os fretes disponíveis ([prototipo](https://github.com/Pedraum789/projeto-caminhao/wiki/Escolha-do-frete-(caminhoneiro)#tela---escolha-do-frete))
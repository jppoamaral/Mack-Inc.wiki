# Caso de Uso
## [Parte do Thiago De Oliveira Aguirre ](https://github.com/jppoamaral/Mack-Inc/wiki/Especifica%C3%A7%C3%A3o-de-Cen%C3%A1rio-de-Caso-de-Uso#gerenciamento-de-vendas)

## [Parte do João Pedro de Paula Oliveira do Amaral](https://github.com/jppoamaral/Mack-Inc/wiki/Especifica%C3%A7%C3%A3o-de-Cen%C3%A1rio-de-Caso-de-Uso#cliente-que-realiza-um-pedido)

## Regras De Negócio

 | Número | Regras de Negocio
 |:-----------:| ----
 |   R1   | Os produtos só serão enviados para as transportadoras mediante ao enfatuamento do pagamento feito pelo cliente e a validação feita pelo sistema.  | 
 | R2     | Pedidos com pagamento não validado, não serão aceitos ou em caso de falta no estoque serão cancelados. E o cliente será informado pelo e-mail cadastrado no sistema.  |
 | R3     | Para efetuar alguma compra terá que efetuar o cadastro no site. |
 | R4     | O fornecedor envia a customização  que é feitas por terceiros. E depois eles enviam para as transportadoras. |


## Realizar Pedido
> Nome: Thiago de Oliveira Aguirre
>  Tia: 32089589


### Histórico da Revisão
 Data       | Versão | Descrição                | Autor
 :--:       | :----: | :-------:                | :---:
 23/09/2021 |   1.0  | Especificação de Cenário | Thiago De oliveira Aguirre
 

### Caso de Realizar pedido 
> Visão do Cliente
 
 | Identificador       | UC001| 
 |:----:               | :-------
 |Nome                 | Realizar pedido
 |Atores               | Cliente
 |Sumário              | Permitir que o cliente realize pedidos no sistema 
 |Complexidade         | Alta
 |Regras do Negócio    | R1, R2 e R3
 |Pré-Condição         | ter uma conta cadastrada no sistema e uma forma de pagamento 
 |Pós-Condição         |  Compra do produto registrada no sistema
 Pontos de Inclusão | Não há
 Pontos de exclusão | Não há

## Fluxo principal

![Fluxo principal](https://cdn.discordapp.com/attachments/907035663264792649/910324556248530984/unknown.png)

## Fluxo alternativo

* Fluxo alternativo passo - 8 - Adicionar novos produtos para compra.

![Fluxo Alternativo passo 8](https://cdn.discordapp.com/attachments/907035663264792649/910328013747523594/unknown.png)

* Fluxo alternativo passo - 9 - Não encontra CEP.

![Fluxo alternativo passo 9](https://cdn.discordapp.com/attachments/907035663264792649/910329471519850557/unknown.png)

* Fluxo alternativo passo - 15 - Não validou o pagamento

![Fluxo Alternativo 15](https://cdn.discordapp.com/attachments/907035663264792649/910331156468236288/unknown.png)

## Cliente que Realiza um Pedido
* Nome: João Pedro de Paula Oliveira do Amaral 
* Tia: 32049390


### Histórico da Revisão
 Data       | Versão | Descrição                | Autor
 :--:       | :----: | :-------:                | :---:
 23/09/2021 |   1.0  | Especificação de Cenário | João Pedro de Paula Oliveira do Amaral 
 
 | Identificador | UC002| 
 :----: | :-------
 Nome                | Realiza pedido
 Atores              | Usuário
 Sumário             | Permite o usuário escolher o produto
 Complexidade        | Alta
 Regras do Negócio   | R1, R2, R3 e R4.
 Pré-Condição        | ter uma conta cadastrada no sistema e e querer uma customização
 Pós-Condição        |  Receber o produto
 Pontos de Inclusão  | Não há
 Pontos de exclusão  | Não há


## Fluxo principal
 
 |Ações do Ator                                        | Ações do Sistema
 |:---                                                 | :----
 |1.Cliente faz cadastro no site                       | 2.Sistema armazena cadastro feito pelo cliente. 
 | | 
 |3.Cliente Seleciona os produtos que deseja comprar.  | 4.Sistema adiciona os produtos selecionados ao carrinho de compras. 
 |                                                     | 5.Sistema reserva no carrinho os produtos selecionados. |
 |                                                     | 6.Sistema autentica e amontoa os dados do pedido. |
 |                                                     | 7.Sistema exibe perguntando pela customização|
 | |
 |8.Cliente escolhe suas customizações                 |9. Sistema verifica o estoque de customização|
 |                                                     |10. Sistema manda mensagem que tem no estoque.
 |                                                     |11. Sistema pede confirmação de customização.
 |                                                     |12. Sistema computa pedido customizado.
   


## Fluxo alternativo_8_Pergunda pela customização

* Fluxo alternativo passo 8

 |Ações do Ator | Ações do Sistema|
 |:--- | :----|
 |8.Cliente escolhe suas customizações |9.Sistema informa que não tem customização para este produto.
 | | 10.Sistema volta para o passo 6 

## Fluxo alternativo_9_Verifica estoque

* Fluxo alternativo passo 9

 |Ações do Ator | Ações do Sistema|
 |:--- | :----|
 | | 10.Sistema verifica se tem no estoque|
 | | 11.Não tem no estoque|
 | | 12.Sistema manda mensagem que não tem no estoque|
 | | 13.Sistema retorna cliente para o passo 3|

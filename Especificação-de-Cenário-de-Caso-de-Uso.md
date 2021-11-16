# Caso de Uso
## [Parte do Thiago De Oliveira Aguirre ](https://github.com/jppoamaral/Mack-Inc/wiki/Especifica%C3%A7%C3%A3o-de-Cen%C3%A1rio-de-Caso-de-Uso#gerenciamento-de-vendas)

## [Parte do João Pedro de Paula Oliveira do Amaral](https://github.com/jppoamaral/Mack-Inc/wiki/Especifica%C3%A7%C3%A3o-de-Cen%C3%A1rio-de-Caso-de-Uso#cliente-que-realiza-um-pedido)

## Regras De Negócio

 Número | Regras de Negocio
:------:| ----
   R1   | Os produtos só serão enviados para as transportadoras mediante ao enfatuamento do pagamento feito pelo cliente e a validação feita pelo sistema.  
 R2     | Pedidos com pagamento não validado, não serão aceitos ou em caso de falta no estoque serão cancelados. E o cliente será informado pelo e-mail cadastrado no sistema.
 R3     | Para efetuar alguma compra terá que efetuar o cadastro no site.
 R4     | O fornecedor envia a customização  que é feitas por terceiros. E depois eles enviam para as transportadoras.


## Realizar Pedido
> Nome: Thiago de Oliveira Aguirre
>  Tia: 32089589


### Histórico da Revisão
 Data       | Versão | Descrição                | Autor
 :--:       | :----: | :-------:                | :---:
 23/09/2021 |   1.0  | Especificação de Cenário | Thiago De oliveira Aguirre
 

### Caso de Realizar pedido 
> Visão do Cliente
 
 | Identificador | UC001| 
 :----: | :-------
 Nome | Realizar pedido
 Atores        | Cliente
 Sumário | Permitir que o cliente realize pedidos no sistema 
 Complexidade | Alta
 Regras do Negócio | R1, R2 e R3
 Pré-Condição | ter uma conta cadastrada no sistema e uma forma de pagamento 
 Pós-Condição |  Compra do produto registrada no sistema
 Pontos de Inclusão | Não há
 Pontos de exclusão | Não há


## Fluxo principal

 | Funções do Ator | Funções do Sistema |
 | :--------: | :----- |
 | 1.Cliente seleciona o produto que deseja comprar | 2.Registra no sistema as informações do pedido |
 |  .  | 3.Conferi se pagou. |
. | 4.Se pagou, manda mensagem. 
   . | 5.Pergunta sobre customização. 
   . | 6.Manda para a customização. 
 7.Pega o produto customizado | .
 8.Manda para transportadora | . 

## Fluxo alternativo

* Fluxo alternativo passo 3

 Funções do Ator | Funções do Sistema
 :------- | :-------
 .  | 3.Confere se pagou 
 . | 4.Não pagou
 . | 5.Manda mensagem 
 6.Avisa para o cliente que não pagou |

* Fluxo alternativo passo 6

 Funções do Ator | Funções do Sistema
 :------- | :-------
 .  | 6.Não manda para customização 
 7.Pega e manda para transportadora | .



## Cliente que Realiza um Pedido
* Nome: João Pedro de Paula Oliveira do Amaral 
* Tia: 32049390


### Histórico da Revisão
 Data       | Versão | Descrição                | Autor
 :--:       | :----: | :-------:                | :---:
 23/09/2021 |   1.0  | Especificação de Cenário | João Pedro de Paula Oliveira do Amaral 
 
 | Identificador | UC002| 
 :----: | :-------
 Nome | Realizar pedido
 Atores        | Cliente
 Sumário |  Faz o pedido, faz o pagamento e recebe o produto.
 Complexidade | Alta
 Regras do Negócio | R1, R2, R3 e R4.
 Pré-Condição | ter uma conta cadastrada no sistema e e querer uma customização
 Pós-Condição |  Receber o produto
 Pontos de Inclusão | Não há
 Pontos de exclusão | Não há


## Fluxo principal
 
Ator | Site da Loja
 :--- | :----
 1.clinte faz pedido |2.Verifica se tem estoque
 3.Paga produto | 4.Confirma compra
 . | 5.Site envia o pedido
 6.Recebe o produto |
   


## Fluxo alternativo

* Fluxo alternativo passo 2

 Ator | Site da Loja
 :--- | :----
 . | 2.verifica se tem no estoque
 3.paga | 3.Não tem no estoque
 .  | 4.Manda mensagem que não tem no estoque
 . | retorna o dinheiro

# Rascunho do Fluxo
![Rascunho do Fluxo](https://cdn.discordapp.com/attachments/784118540584222720/891756790134489138/Jao_proj.drawio.png)

[Rascunho do fluxo](https://cdn.discordapp.com/attachments/784118540584222720/891756790134489138/Jao_proj.drawio.png)

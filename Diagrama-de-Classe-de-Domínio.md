## Diagrama de Classe de Domínio

![Diagrama](https://cdn.discordapp.com/attachments/907035663264792649/912512448983072788/unknown.png)

[Diagrama de Classe de Domínio](https://cdn.discordapp.com/attachments/907035663264792649/912512448983072788/unknown.png)

## Dicionário de dados 

Classe | Atributos | Descrição
:-------- | :----- | :------
Cliente | CPF, Nome e e-mail| aquele que faz o pedido e paga.
Pedido |ID do pedido e Data | Computa o pedido e a data.
Departamento de Vendas | ID do produto | registro do produto.
Customização | ID do produto e descrição da customização | Recebe o pedido do departamento de vendas e customiza o produto.
Pagamento | CPF, Valor e Formas de pagamento | Método de pagamento do pedido
Serviço de entrega | CNPJ | entrega o pedido.
 



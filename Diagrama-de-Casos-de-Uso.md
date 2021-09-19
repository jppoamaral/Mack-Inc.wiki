## Cenário de negócios 
Nosso cenário é inspirado em uma loja de varejo de eletrônicos, onde alguns produtos podem ser customizados. O diferencial de nossos serviços é a alta qualidade de nossos produtos e os menores preços do mercado, além do melhor atendimento ao cliente do mercado.

Nosso sistema é gerenciado pelo nosso Departamento de Tecnologia. O Departamento de Customização atende todas as solicitações online e físicas de produtos customizados. Nossa loja física está localizada em São Paulo, onde temos nosso estoque de todos os itens que vendemos e utilizamos para customização. Para entrega de nossos produtos, utilizamos serviços

# Diagrama de casos de uso
![diagrama de caso de uso](https://cdn.discordapp.com/attachments/784118540584222720/889257150281580544/Untitled_Diagram.png)

[Link para o diagrama original](https://cdn.discordapp.com/attachments/784118540584222720/889257150281580544/Untitled_Diagram.png)
# Dicionário de dados
## Atores

* **Cliente:** Faz, paga e recebe o Pedido;
* **Departamento de Vendas:** Resgista o Pedido no Sistema e recebe o pagamento;
* **Sistema:** Analisa o pedido, Confere o estoque e Manda uma solicitação para o Departamento de Customização;
* **Departamento de Customização:** Realiza a customização do pedido e retorna o produto para o Departamento de Vendas;
* **Serviço de entrega:** Recebe o produto e envia para o Cliente.

## Hierarquia de processos

 Hierarquia | Atores
 ----       | -------
 1°         | Cliente
 2°         | Departamento de vendas
 3°         | Sistema
 4°         | Departamento de customização
 5°         | Serviço de entrega
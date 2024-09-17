**O banco de dados em MongoDB foi elaborado para conter as informações das entidades do negócio como descrita a seguir.**

***
# Modelo Entidade-Relacionamento

### 1. Produto
* Id: Identificador único do produto.
* Name: Nome do produto.
* Description: Descrição do produto.
* Price: Preço do produto.
* Categoria: Categoria do produto.

### 2. Combo
* Lanche (nullable): Produto que é o lanche.
* Acompanhamento (nullable): Produto que é o acompanhamento.
* Bebida (nullable): Produto que é a bebida.
* Sobremesa (nullable): Produto que é a sobremesa.

> Lanche, Acompanhamento, Bebida, e Sobremesa são itens de Produto e são opcionais (nullable), permitindo a flexibilidade de criação de combos com diferentes combinações.
> Combo possui vários Produtos. (1-N)
> Combo pertence a um Pedido. (N-1)

### 3. Pedido
* Id: Identificador único do pedido.
* CreatedAt: Data e hora em que o pedido foi criado.
* TotalPrice: Preço total do pedido.
* QueueKey: Senha para retirada do pedido pelo cliente.
* AddedToQueueAt: Data e hora em que o pedido foi adicionado à fila.
* Status: Status atual do pedido.
* Cpf (nullable): CPF do cliente que fez o pedido.
* Combos: Array de Combo
* Pagamentos: Array de Pagamento

> Pedido possui vários Combos. (1-N)
> Pedido possui vários Pagamentos (1-N)

### 4. Pagamento
* Id: Identificador único do pagamento.
* IsAccepted: Booleano indicando se o pagamento foi aceito.
* RegisteredAt: Data e hora em que o pagamento foi registrado.


***
# Diagrama Entidade-Relacionamento

![TechChallenge-database](https://github.com/user-attachments/assets/60b2c390-73f0-4814-93d2-8d903d4b6946)

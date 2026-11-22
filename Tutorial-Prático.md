# **Tutorial Prático**

Nesta etapa, vamos desenvolver um pequeno exemplo utilizando o StockManager.js. O objetivo é demonstrar como importar o framework, cadastrar um produto e realizar operações básicas de gerenciamento de estoque.

Ao final, será possível executar o código e visualizar os resultados diretamente no terminal.

## **Preparando o projeto**

Antes de começar, certifique-se de que o Node.js está instalado e que os arquivos do StockManager.js estão disponíveis.

Na pasta do projeto, crie um arquivo chamado `example.js`. A estrutura ficará assim:

```text
StockManager/
├── StockManager.js
├── example.js
└── products.json
```

O arquivo `products.json` será criado automaticamente pelo framework quando necessário.

## **Escrevendo o código**

Dentro do arquivo `example.js`, adicione o seguinte código:

```javascript
// 1. Importa o framework.
const StockManager = require("./StockManager");

// 2. Cria uma instância do StockManager.
const estoque = new StockManager();

// 3. Cadastra um produto.
estoque.addProduct({
    id: 1,
    name: "Teclado Mecânico",
    category: "Periféricos",
    price: 150,
    quantity: 5,
    minQuantity: 3
});

// 4. Consulta e exibe o produto cadastrado.
console.log("Produto cadastrado:");
console.log(estoque.getProduct(1));

// 5. Adiciona unidades ao estoque.
estoque.addStock(1, 5);

// 6. Consulta a quantidade atual.
console.log("Estoque atual:", estoque.getStock(1));

// 7. Verifica os produtos com estoque baixo.
console.log("Produtos com estoque baixo:");
console.log(estoque.getLowStock());
```

## **Entendendo o código**

**1. Importação do framework**

```javascript
const StockManager = require("./StockManager");
```

Essa linha importa a classe StockManager.js para que suas funcionalidades possam ser utilizadas no projeto.

**2. Criação de uma instância**

```javascript
const estoque = new StockManager();
```

Cria um objeto chamado `estoque`, que permite acessar os métodos disponibilizados pelo framework.

**3. Cadastro de produto**

```javascript
estoque.addProduct({
    id: 1,
    name: "Teclado Mecânico",
    category: "Periféricos",
    price: 150,
    quantity: 5,
    minQuantity: 3
});
```

O método `addProduct()` cadastra um novo produto. As informações são enviadas como um objeto JavaScript, e o framework realiza as validações antes de armazená-las.

**4. Consulta de produto**

```javascript
estoque.getProduct(1);
```

O método `getProduct()` procura um produto pelo ID informado. Nesse exemplo, estamos buscando o produto de ID 1.

**5. Entrada de estoque**

```javascript
estoque.addStock(1, 5);
```

O método `addStock()` adiciona cinco unidades ao produto de ID 1.

**6. Consulta de quantidade**

```javascript
estoque.getStock(1);
```

Retorna a quantidade disponível do produto. Como inicialmente havia cinco unidades e adicionamos mais cinco, o resultado será 10.

**7. Verificação de estoque baixo**

```javascript
estoque.getLowStock();
```

Retorna todos os produtos cuja quantidade disponível seja igual ou inferior à quantidade mínima estabelecida.

## **Executando o projeto**

Após salvar o arquivo `example.js`, abra o terminal na pasta do projeto e execute:

```bash
node example.js
```

Se tudo estiver funcionando corretamente, o terminal apresentará informações semelhantes às seguintes:

```text
Produto cadastrado:
{
  id: 1,
  name: 'Teclado Mecânico',
  category: 'Periféricos',
  price: 150,
  quantity: 5,
  minQuantity: 3
}

Estoque atual: 10

Produtos com estoque baixo:
[]
```

O resultado `[]` indica que nenhum produto está com estoque igual ou abaixo de sua quantidade mínima.

## **Dicas para evitar erros**

- **Erro "Cannot find module './StockManager'":** verifique se o arquivo `StockManager.js` está na mesma pasta que o `example.js` e se o nome foi escrito corretamente.
- **Erro "require is not defined":** verifique se o projeto não está configurado como ES Modules por meio de `"type": "module"` no `package.json`. O código atual utiliza CommonJS.
- **Erro de validação:** confira se o produto possui todos os campos obrigatórios e se os valores respeitam as regras do framework. Por exemplo, o ID deve ser um inteiro positivo e o preço deve ser maior que zero.
- **Erro "node não é reconhecido":** verifique se o Node.js foi instalado corretamente e se está disponível no PATH do sistema.

## **Resultado final**

Parabéns! Você executou seu primeiro projeto utilizando o StockManager.js.

Com poucas linhas de código, foi possível cadastrar um produto, consultar suas informações, movimentar o estoque e verificar a necessidade de reposição.

Além disso, todas as alterações realizadas são armazenadas automaticamente no arquivo `products.json`, permitindo que os dados permaneçam disponíveis mesmo após o encerramento do programa.

[[Voltar | Home]]
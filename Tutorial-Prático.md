# **5 - Referência da API — Métodos do StockManager**

Esta seção apresenta os métodos disponibilizados pelo StockManager.js, explicando suas funcionalidades, parâmetros e retornos. O objetivo é permitir que o desenvolvedor consulte os recursos do framework e identifique quais métodos utilizar de acordo com as necessidades de sua aplicação.

Os métodos estão divididos em duas categorias: métodos públicos, que podem ser utilizados diretamente pelo desenvolvedor, e métodos internos, responsáveis pelo funcionamento do framework.

## **5.1 - Métodos Públicos**

### **1. addProduct(product)**

**Descrição:** realiza o cadastro de um novo produto no estoque, verificando se todas as informações fornecidas são válidas e se o ID ainda não está sendo utilizado.

**Parâmetro:**
- `product`: objeto contendo as informações do produto:
  - `id`: identificador único e inteiro positivo.
  - `name`: nome do produto, com mais de 3 caracteres.
  - `category`: categoria do produto.
  - `price`: preço numérico positivo.
  - `quantity`: quantidade inicial, representada por um inteiro não negativo.
  - `minQuantity`: quantidade mínima de estoque, representada por um inteiro não negativo.

**Retorno:** objeto do produto cadastrado.

**Exemplo:**

```javascript
estoque.addProduct({
    id: 1,
    name: "Teclado Mecânico",
    category: "Periféricos",
    price: 150,
    quantity: 10,
    minQuantity: 3
});
```

### **2. getProduct(id)**

**Descrição:** procura e retorna um produto específico utilizando seu ID.

**Parâmetro:**
- `id`: identificador do produto.

**Retorno:** objeto do produto encontrado ou `null`, caso não exista.

**Exemplo:**

```javascript
const produto = estoque.getProduct(1);
console.log(produto);
```

### **3. getAllProducts()**

**Descrição:** retorna todos os produtos cadastrados no estoque.

**Parâmetros:** nenhum.

**Retorno:** array contendo todos os produtos.

**Exemplo:**

```javascript
const produtos = estoque.getAllProducts();
console.log(produtos);
```

### **4. updateProduct(id, updates)**

**Descrição:** atualiza uma ou mais informações de um produto existente. Os campos não informados permanecem inalterados. O ID não pode ser modificado.

**Parâmetros:**
- `id`: identificador do produto que será atualizado.
- `updates`: objeto contendo os campos que deverão ser modificados. Pode receber `name`, `category`, `price`, `quantity` e `minQuantity`.

**Retorno:** objeto do produto atualizado.

**Exemplo:**

```javascript
estoque.updateProduct(1, {
    price: 180,
    minQuantity: 5
});
```

### **5. deleteProduct(id)**

**Descrição:** remove um produto do estoque utilizando seu ID. A operação também registra a exclusão no histórico de movimentações.

**Parâmetro:**
- `id`: identificador do produto que será excluído.

**Retorno:** `true` quando a exclusão é realizada ou `false` quando o produto não é encontrado.

**Exemplo:**

```javascript
estoque.deleteProduct(1);
```

### **6. addStock(id, quantity)**

**Descrição:** adiciona unidades ao estoque de um produto. A quantidade informada deve ser um inteiro positivo. A operação é registrada no histórico.

**Parâmetros:**
- `id`: identificador do produto.
- `quantity`: quantidade de unidades que será adicionada.

**Retorno:** objeto do produto com a quantidade atualizada.

**Exemplo:**

```javascript
estoque.addStock(1, 10);
```

### **7. removeStock(id, quantity)**

**Descrição:** remove unidades do estoque de um produto. O método verifica se existe quantidade suficiente para realizar a operação e registra a saída no histórico.

**Parâmetros:**
- `id`: identificador do produto.
- `quantity`: quantidade de unidades que será retirada.

**Retorno:** objeto do produto com a quantidade atualizada.

**Exemplo:**

```javascript
estoque.removeStock(1, 3);
```

### **8. getStock(id)**

**Descrição:** consulta a quantidade atual disponível de determinado produto.

**Parâmetro:**
- `id`: identificador do produto.

**Retorno:** número inteiro correspondente à quantidade disponível.

**Exemplo:**

```javascript
const quantidade = estoque.getStock(1);
console.log(quantidade);
```

### **9. getLowStock()**

**Descrição:** identifica todos os produtos cuja quantidade disponível seja igual ou inferior à quantidade mínima estabelecida.

**Parâmetros:** nenhum.

**Retorno:** array contendo todos os produtos que atendem à condição.

**Exemplo:**

```javascript
const produtosBaixoEstoque = estoque.getLowStock();
console.log(produtosBaixoEstoque);
```

### **10. getOutOfStock()**

**Descrição:** identifica todos os produtos que estão completamente sem unidades disponíveis no estoque.

**Parâmetros:** nenhum.

**Retorno:** array contendo os produtos cuja quantidade seja igual a zero.

**Exemplo:**

```javascript
const produtosEsgotados = estoque.getOutOfStock();
console.log(produtosEsgotados);
```

### **11. filterByCategory(category)**

**Descrição:** filtra os produtos cadastrados de acordo com a categoria informada. A comparação não diferencia letras maiúsculas e minúsculas.

**Parâmetro:**
- `category`: nome da categoria desejada.

**Retorno:** array contendo os produtos pertencentes à categoria informada.

**Exemplo:**

```javascript
const perifericos = estoque.filterByCategory("Periféricos");
console.log(perifericos);
```

### **12. getMovementHistory(productId)**

**Descrição:** consulta o histórico de movimentações do estoque. Pode retornar todas as movimentações registradas ou somente aquelas relacionadas a um produto específico.

**Parâmetro:**
- `productId` (opcional): identificador do produto cujas movimentações serão consultadas.

**Retorno:** array contendo os registros de movimentação.

Cada registro apresenta:
- `productId`: ID do produto.
- `productName`: nome do produto no momento da movimentação.
- `type`: tipo de movimentação (`CADASTRO`, `EXCLUSAO`, `ENTRADA` ou `SAIDA`).
- `quantity`: quantidade envolvida na operação.
- `previousQuantity`: quantidade anterior.
- `currentQuantity`: quantidade após a operação.
- `date`: data e horário da movimentação.

**Exemplos:**

Consultar todo o histórico:

```javascript
const historico = estoque.getMovementHistory();
console.log(historico);
```

Consultar o histórico de um produto específico:

```javascript
const historicoProduto = estoque.getMovementHistory(1);
console.log(historicoProduto);
```

## **5.2 - Métodos Internos**

Além dos métodos disponíveis para utilização direta, o StockManager possui funções internas responsáveis pelo armazenamento, validação e registro das operações.

Esses métodos são utilizados pelo próprio framework durante sua execução e não precisam ser chamados diretamente pelo desenvolvedor.

### **13. readData()**

**Descrição:** realiza a leitura do arquivo JSON utilizado pelo framework, recuperando os produtos cadastrados e o histórico de movimentações.

**Parâmetros:** nenhum.

**Retorno:** objeto contendo os arrays `products` e `movements`.

### **14. saveData(data)**

**Descrição:** salva as informações atualizadas no arquivo JSON, garantindo a persistência dos produtos e do histórico de movimentações.

**Parâmetro:**
- `data`: objeto contendo os dados que serão armazenados.

**Retorno:** não possui retorno específico.

### **15. validateProduct(product)**

**Descrição:** verifica se as informações de um produto atendem às regras de validação estabelecidas pelo framework, impedindo o cadastro ou a atualização de informações inválidas.

**Parâmetro:**
- `product`: objeto contendo os dados do produto que será validado.

**Retorno:** não possui retorno específico. Caso alguma informação seja inválida, lança um erro com a descrição do problema.

### **16. registerMovement(data, product, type, quantity, previous, current)**

**Descrição:** registra uma movimentação no histórico do estoque, armazenando informações sobre o produto, o tipo de operação, a quantidade movimentada e os valores anteriores e posteriores à operação.

**Parâmetros:**
- `data`: conjunto de dados que contém o histórico.
- `product`: produto relacionado à movimentação.
- `type`: tipo da operação realizada.
- `quantity`: quantidade envolvida.
- `previous`: quantidade disponível antes da operação.
- `current`: quantidade disponível após a operação.

**Retorno:** não possui retorno específico. O registro é adicionado ao array de movimentações.

## **5.3 - Resumo dos Métodos**

| Método | Finalidade |
|---|---|
| `addProduct()` | Cadastrar produtos |
| `getProduct()` | Consultar um produto |
| `getAllProducts()` | Listar todos os produtos |
| `updateProduct()` | Atualizar informações |
| `deleteProduct()` | Excluir produtos |
| `addStock()` | Adicionar unidades |
| `removeStock()` | Retirar unidades |
| `getStock()` | Consultar quantidade |
| `getLowStock()` | Identificar estoque baixo |
| `getOutOfStock()` | Identificar produtos esgotados |
| `filterByCategory()` | Filtrar por categoria |
| `getMovementHistory()` | Consultar movimentações |
| `readData()` | Ler os dados armazenados |
| `saveData()` | Salvar os dados |
| `validateProduct()` | Validar informações |
| `registerMovement()` | Registrar movimentações |

**Observação:** os métodos internos são utilizados pelo próprio StockManager. Embora estejam presentes na implementação atual, não fazem parte da interface de utilização comum do framework.

Com essa referência, o desenvolvedor possui uma visão completa das funcionalidades disponibilizadas pelo StockManager.js e pode consultar os métodos necessários durante o desenvolvimento de suas aplicações.

[[Voltar | Home]]
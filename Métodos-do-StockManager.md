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
... (199 linhas)

[[Voltar | Home]]
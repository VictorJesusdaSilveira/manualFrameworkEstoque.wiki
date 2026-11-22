# **Guia de Instalação e Setup**

Este guia apresenta o processo de instalação e configuração do StockManager.js, permitindo que desenvolvedores preparem seu ambiente de desenvolvimento e executem o projeto localmente. Aqui estão contemplados os procedimentos de instalação para os sistemas operacionais Windows e Linux.

## **Ferramentas**

### **Ferramentas necessárias**

**Node.js:** ambiente necessário para executar o StockManager.js, permitindo a utilização de módulos nativos como `fs` e `path`, responsáveis pela leitura e gravação dos dados no arquivo JSON. Recomenda-se instalar uma versão LTS disponível no [site oficial do Node.js](https://nodejs.org/).

**Git (opcional):** ferramenta utilizada para clonar o repositório diretamente do GitHub e gerenciar suas versões.

### **Ferramentas recomendadas**

**Editor de código:** qualquer editor ou IDE com suporte à edição de arquivos JavaScript pode ser utilizado. Visual Studio Code, Sublime Text, Notepad++ e WebStorm são exemplos.

**Observação:** O StockManager.js foi desenvolvido utilizando JavaScript e Node.js, não estando vinculado a um editor específico. Não são necessárias dependências externas ou a instalação de pacotes adicionais pelo npm.

## **Obtendo o projeto**

Para começar a utilizar o StockManager.js, é necessário obter os arquivos do projeto por meio do repositório disponibilizado no GitHub.

Existem duas maneiras de realizar esse procedimento:

### Clonando o repositório pelo Git

**1.** Acesse o repositório do StockManager.js no GitHub.  
**2.** Clique no botão Code.  
**3.** Copie o endereço HTTPS do repositório.  
**4.** Abra o terminal do computador.  
**5.** Navegue até a pasta onde deseja armazenar o projeto.  
**6.** Execute o seguinte comando:

`git clone https://github.com/VictorJesusdaSilveira/StockManager.git`

**7.** Entre na pasta do projeto:

`cd StockManager`

Caso não possua o Git instalado, também é possível obter os arquivos manualmente:

### Baixando diretamente pelo GitHub

**1.** Acesse o repositório do StockManager.js.  
**2.** Clique no botão Code.  
**3.** Selecione a opção Download ZIP.  
**4.** Aguarde o download.  
**5.** Extraia o conteúdo do arquivo ZIP para uma pasta de sua preferência.  
**6.** Após concluir o procedimento, os arquivos estarão disponíveis localmente.

## **Abrindo o projeto**

Com os arquivos baixados, abra a pasta do StockManager.js utilizando qualquer editor de código de sua preferência.

**1.** Localize a pasta onde os arquivos foram salvos.  
**2.** Abra o editor de código instalado no computador.  
**3.** Utilize a opção de abrir pasta ou diretório.  
**4.** Selecione a pasta do projeto.  
**5.** Localize o arquivo StockManager.js.  
**6.** O arquivo estará disponível para consulta, edição e integração com outros projetos desenvolvidos em Node.js.

## **Integrando o StockManager.js a um projeto Node.js**

Para utilizar o StockManager.js em outro projeto desenvolvido com Node.js, é necessário importar o arquivo do framework no código JavaScript.

Dentro do arquivo responsável pela utilização do framework, adicione a seguinte referência:

`const StockManager = require("./StockManager");`

Em seguida, crie uma instância para acessar suas funcionalidades:

`const estoque = new StockManager();`

A partir desse momento, os métodos disponibilizados pelo framework poderão ser utilizados conforme as necessidades da aplicação.

Para executar o projeto, abra o terminal na pasta correspondente e utilize o comando:

`node example.js`

**Observação:** o caminho utilizado na importação deve corresponder à localização do arquivo `StockManager.js` em relação ao arquivo que está utilizando o framework.

## **Armazenamento dos dados**

O arquivo `products.json`, utilizado para armazenar os produtos e o histórico de movimentações, será criado automaticamente pelo framework caso ainda não exista.

Todas as alterações realizadas por meio das operações de cadastro, atualização, exclusão e movimentação de estoque são armazenadas nesse arquivo, permitindo que os dados permaneçam disponíveis mesmo após o encerramento do programa.

## **Considerações finais**

Após concluir todas as etapas, o StockManager.js estará pronto para ser utilizado em projetos compatíveis com Node.js.

Por utilizar JavaScript e recursos nativos do Node.js, o framework não depende de bibliotecas externas ou de um editor específico para funcionar.

O desenvolvedor poderá utilizar o editor de sua preferência para consultar os arquivos e integrar o framework às suas aplicações, respeitando a estrutura necessária para seu funcionamento.

[[Voltar | Home]]
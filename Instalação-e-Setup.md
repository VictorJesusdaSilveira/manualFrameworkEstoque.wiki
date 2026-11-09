# **Guia de Instalação e Setup**

Este guia apresenta o processo de instalação e configuração do StockManager.js, permitindo que desenvolvedores preparem seu ambiente de desenvolvimento e executem o projeto localmente. Aqui estão contemplados os procedimentos de instalação para os sistemas operacionais Windows e Linux.


***


## **Ferramentas**

### **Ferramentas necessárias**

**Navegador atualizado:** necessário para executar e testar a aplicação, com suporte a HTML5, CSS3, JavaScript e DOM. Recomenda-se Google Chrome, Mozilla Firefox ou Microsoft Edge.

**Git (opcional):** ferramenta utilizada para clonar o repositório diretamente do GitHub e gerenciar suas versões.


### **Ferramentas recomendadas**

**Editor de código:** qualquer editor ou IDE com suporte à edição de arquivos JavaScript e HTML pode ser utilizado. Visual Studio Code, Sublime Text, Notepad++ e WebStorm são exemplos.

**Observação:** O StockManager.js foi desenvolvido utilizando JavaScript e sua utilização não está vinculada a um editor específico. Também não é necessária a instalação de Node.js ou npm para sua integração básica com arquivos HTML.


***


## **Obtendo o projeto**

Para começar a utilizar o StockManager.js, é necessário obter os arquivos do projeto por meio do repositório disponibilizado no GitHub.

Existem duas maneiras de realizar esse procedimento:

### Clonando o repositório pelo Git
**1-** Acesse o repositório do StockManager.js no GitHub. <br>
**2-** Clique no botão Code. <br>
**3-** Copie o endereço HTTPS do repositório. <br>
**4-** Abra o terminal do computador. <br>
**5-** Navegue até a pasta onde deseja armazenar o projeto. <br>
**6-** Execute o seguinte comando: <br>

_git clone https://github.com/VictorJesusdaSilveira/StockManager.git_


Caso não possua o Git instalado, também é possível obter os arquivos manualmente:

### Baixando diretamente pelo GitHub
**1-** Acesse o repositório do StockManager.js. <br>
**2-** Clique no botão Code. <br>
**3-** Selecione a opção Download ZIP. <br>
**4-** Aguarde o download. <br>
**5-** Extraia o conteúdo do arquivo ZIP para uma pasta de sua preferência. <br>
**6-** Após concluir o procedimento, os arquivos estarão disponíveis localmente.


***


## **Abrindo o projeto**

Com os arquivos baixados, abra a pasta do StockManager.js utilizando qualquer editor de código de sua preferência.

**1-** Localize a pasta onde os arquivos foram salvos. <br>
**2-** Abra o editor de código instalado no computador. <br>
**3-** Utilize a opção de abrir pasta ou diretório. <br>
**4-** Selecione a pasta do projeto. <br>
**5-** Localize o arquivo StockManager.js. <br>
**6-** O arquivo estará disponível para consulta, edição e integração com outros projetos HTML.


***


## **Integrando o StockManager.js ao HTML**

Para utilizar o StockManager.js em uma página HTML, é necessário vincular o arquivo JavaScript ao documento.

Dentro do arquivo HTML, adicione a seguinte referência:

_<script src="StockManager.js"></script>_

Recomenda-se inserir essa referência antes do fechamento da tag _</body>_, garantindo que os elementos HTML sejam carregados antes da execução do JavaScript.

Caso o arquivo esteja armazenado em outra pasta, será necessário informar o caminho correto. Por exemplo:

_<script src="js/StockManager.js"></script>_

**Importante:** a integração depende da correspondência entre os IDs e tags utilizados no JavaScript e os elementos existentes no HTML. Portanto, é necessário manter essa estrutura de acordo com o funcionamento esperado pelo StockManager.js.


***


## **Executando o projeto**

Após realizar a integração, basta executar o documento HTML em um navegador.

Existem duas maneiras de realizar esse procedimento:

**Execução direta pelo navegador:**
**1-** Localize o arquivo HTML principal.
**2-** Clique duas vezes sobre ele.
**3-** Aguarde a abertura no navegador.
**4-** Verifique se a página foi carregada corretamente.

**Execução utilizando servidor local:**

Também é possível utilizar um servidor local para executar o projeto durante o desenvolvimento.

Uma alternativa é utilizar a extensão Live Server, disponível para o Visual Studio Code.

**1-** Abra o projeto no VS Code.
**2-** Acesse a aba de extensões.
**3-** Pesquise por Live Server.
**4-** Instale a extensão.
**5-** Abra o arquivo HTML principal.
**6-** Clique em Go Live.
**7-** O navegador será aberto automaticamente com a aplicação em execução.

A utilização do Live Server é opcional e não representa uma dependência do StockManager.js.


***


## **Verificando o funcionamento**

Para confirmar que a instalação e a integração foram realizadas corretamente, siga os procedimentos:

**1-** Abra a página HTML no navegador.
**2-** Verifique se os elementos da interface estão sendo exibidos corretamente.
**3-** Teste as funcionalidades disponibilizadas pelo StockManager.js.
**4-** Pressione F12 para abrir as ferramentas de desenvolvedor.
**5-** Acesse a aba Console.
**6-** Verifique se existem mensagens de erro relacionadas ao JavaScript ou à identificação dos elementos HTML.
**7-** Caso as funcionalidades estejam operando conforme esperado e não existam erros que comprometam a execução, a integração foi concluída com sucesso.


***


## **Considerações finais**

Após concluir todas as etapas, o StockManager.js estará pronto para ser utilizado em projetos HTML compatíveis.

Por ser desenvolvido em JavaScript puro, o projeto permite integração com diferentes ambientes de desenvolvimento, sem exigir um editor específico ou a instalação de ferramentas adicionais como Node.js e npm para sua utilização básica.

O desenvolvedor poderá utilizar o editor de sua preferência para modificar os arquivos e realizar a integração, mantendo a estrutura necessária para o funcionamento correto do StockManager.js.

[[Voltar]]
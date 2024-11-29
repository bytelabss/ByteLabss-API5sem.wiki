# Objetivo

Os testes de unidade são executados após a fase de codificação no ciclo de vida de desenvolvimento da tarefa. Seu objetivo é identificar erros de programação, problemas de qualidade do código e possíveis vulnerabilidades de segurança. Assim que a codificação é finalizada e todos os testes são aprovados, pode ser feito um Pull Request para a branch Main.

# Tecnologia Utilizadas

## Frontend

Vitest: Foi utizado pois permite que os testes sejam recarregados rapidamente à medida que o código é alterado, acelerando o feedback enquanto escreve e ajusta testes e é desenvolvido especificamente para projetos que utilizam o Vite.

## Backend

JUnit: Foi utilizado pois permite organizar testes unitários de forma clara, criando classes e métodos de teste bem definidos para diferentes partes do código.

# Execução dos Testes

## Cenários de Testes

Renderização Inicial

* Objetivo: Garantir que o componente renderize sem erros e atenda aos requisitos da aplicação e do cliente.
* Cenário: O componente é montado e exibido na tela.
* Expectativa: O componente deve ser renderizado corretamente, sem lançar exceções.

Verificação de Dados

* Objetivo: Verificar se os dados são carregados e exibidos corretamente, conforme os requisitos da aplicação e do cliente.
* Cenário: O componente carrega dados de uma fonte simulada e os exibe na tela.
* Expectativa: Os dados devem aparecer de forma correta na interface do usuário.

Interações do Usuário

* Objetivo: Testar as principais interações do usuário, como cliques e navegação, garantindo que cumpram os requisitos da aplicação e do cliente.
* Cenário: O usuário interage com elementos clicáveis do componente.
* Expectativa: As interações devem produzir os efeitos esperados, como atualização de dados ou navegação.

# Desenvolvimento de um Teste de Unidade

Os desenvolvedores responsáveis pelas tasks também são responsáveis pela criação e correção dos testes unitários. Isso garante que os testes estejam alinhados com os requisitos da task e validem corretamente a funcionalidade implementada.

De acordo com a estratégia de branches adotada, todos os testes unitários criados devem seguir a nomenclatura estabelecida, assim como o padrão de mensagens de commit.

### Nome da Branch

`idTask-DescricaoTask`

### Mensagem do commit

`test: adição de lógica e correção de teste`

# Execuções

Antes de realizar o merge na branch main, é necessário executar os testes de unidade após o desenvolvimento de uma nova feature ou qualquer correção. Os comandos para rodar os testes de unidade são:

### Frontend

`npm install`

`npm run test:unit`

### Backend

`mvn clean install`

`mvn test`

O merge na branch main só deve ser realizado se todos os testes de unidade forem aprovados. Caso contrário, a mesclagem não deve ocorrer até que o código passe em todos os testes de unidade.

# Estrutura das Pastas

Os testes de unidade referentes ao frontend devem estar armazenados dentro de uma única pasta: ..\components\tests

Os testes de unidade referentes ao backend devem estar armazenados dentro de uma única pasta: ..\api\testesUnitarios

Os arquivos de teste referentes ao frontend devem possuir o prefixo referenciando o que está sendo testado e o sufixo e extensão test.js

Os arquivos de teste referentes ao backend devem possuir o prefixo referenciando o que está sendo testado e o sufixo e extensão spec.java

### Frontend

![Estrutura Frontend](https://github.com/nicursino/img/blob/main/pasta_front.png)

### Backend

![Estrutura Backend](https://github.com/nicursino/img/blob/main/pasta_back.png)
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

# Documentação Técnica de Testes Unitários no Backend

## Introdução

Esta documentação tem como objetivo explicar a importância dos testes unitários criados para o backend do projeto. Ela destaca como esses testes contribuem para a integridade do código, para o processo de ETL e para o funcionamento correto dos endpoints da API. Os testes unitários são fundamentais no ciclo de desenvolvimento de software, pois garantem que cada componente do sistema funcione como esperado de forma isolada.

## Importância dos Testes Unitários

### 1. Garantia de Funcionalidade Isolada

Testes unitários verificam o funcionamento de componentes específicos do sistema de forma isolada, essencial para identificar erros em unidades específicas do código e facilitar a correção de bugs.

### 2. Manutenção da Integridade do Código

Ao validar cada unidade do código individualmente, os testes unitários ajudam a manter a integridade geral. Mudanças em uma parte do sistema podem ser rapidamente verificadas para assegurar que não impactem outras áreas, preservando o comportamento esperado.

### 3. Confiabilidade no Processo de ETL

No processo de ETL (Extract, Transform, Load), a confiabilidade é fundamental. Os testes unitários garantem o correto funcionamento de cada etapa:

* Extração (Extract): Verifica se os dados são extraídos corretamente de diferentes fontes.
* Transformação (Transform): Assegura que os dados sejam transformados corretamente de acordo com as regras de negócio.
* Carregamento (Load): Garante que os dados transformados sejam carregados corretamente no banco de dados.

### 4. Validação dos Endpoints da API

Os endpoints da API conectam o cliente ao servidor. Testes unitários garantem que esses pontos de contato funcionem corretamente, retornando dados esperados e lidando adequadamente com as entradas dos usuários.
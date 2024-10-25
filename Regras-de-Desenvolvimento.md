# 🌱 Estratégia de Branches

<details>
  <summary>Detalhes:</summary>
  
  <br>

  Padrão baseado no padrão GitFlow [GitFlow Workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow)

  ### Ciclo de vida das branches
  >As branches temporárias ( `hotfix` e `feature` ), podem ser criadas a qualquer momento, mas precisam ser deletedas logo após o Pull Request referente a elas for aprovado.
  >As branches permanentes são criadas no início do projeto, e como o nome sugere, não devem ser excluídas em nenhuma ocasião.

  ### Tipos de branch

  #### Branches permanentes

  **main**  
  >**Definição**: Branch principal, pronta para produção, apenas código estável deve estar nessa branch.
  >
  >**Merge**: Apenas com a branch `dev`, e branches `hotfix`. Todo merge para a branch `main` deve possuir uma tag relativa à sprint que está sendo entregue.
  >
  >A partir de 15/09, ficou definido que nenhum commit de desenvolvimento deveria ser feito diretamente na branch `main`.
  
  **dev**  
  >**Definição**: Branch de desenvolvimento, usada para integração de todas as features, e para teste antes da entrega da sprint.
  >
  >**Merge**: Com a branch `main` ao final de cada sprint, se todos os testes e CI forem realizados com sucesso, e com branches do tipo `feature` para atualizar o ambiente de desenvolvimento.
  
  #### Branches temporárias
  
  **hotfix**
  >**Definição**: Branch para conserto de bugs e pequenas adições/remoções em tasks já finalizadas. Sempre deve ser criada a partir da branch `dev`. Uma branch hotfix pode ser criada a partir da `main`, porém apenas em casos de emergência, e com aviso prévio ao time.
  >
  >**Merge**: Sempre com a branch na qual a hotfix foi baseada, após review e aprovação do PR e sucesso do CI.
  
  **Regras de nomenclatura**:
  >* Usar somente letras minúsculas.
  >* Usar traço `-` para os espaços.
  >* Sempre começar por `hotfix-`, seguido de uma das três opções (main, dev, ou byte-{numero-do-card}), e por fim mencionar o que está sendo alterado.

  <br>
  
  **Exemplos de nomenclatura**:  
  - `hotfix-main-corrigir-rotas`
  - `hotfix-dev-ajustar-estilo`
  - `hotfix-byte-105-remover-import`

  <br>
  
  **feature**
  >**Definição**: Branch para desenvolvimento de uma nova feature ou task, criada sempre a partir da branch `dev`.
  >
  >**Merge**: Sempre com a branch `dev`, ao final do desenvolvimento da task, após review e aprovação do PR e sucesso do CI.
  >
  >A partir de 15/09, ficou definido que todas as branches de feature devem ter o nome de acordo com o nome das tasks no Jira, e ao final do seu ciclo de vida, elas deves ser mergeadas na branch dev.
  
  **Regras de nomenclatura**:
  >* Usar somente letras minúsculas, a não ser que esteja utilizando a geração automática de branch do Jira.
  >* Usar traço `-` para os espaços.
  >* Garantir integração com o Jira (começando sempre com `byte-` seguido do número do card, e depois um resumo da task em poucas palavras)

  <br>
  
  **Exemplos de nomenclatura**:  
  - `byte-123-criar-login`
  - `byte-95-ajustar-relatório`
  - `byte-104-implementar-modal-dashboard`
    
    
</details>

<br>

# 🏷️ Estratégia de Commits

<details>
  <summary>
    Detalhes:
  </summary>

  <br>

  Padrão baseado no [Conventional Commits](https://www.conventionalcommits.org/pt-br/v1.0.0-beta.4/)
  
  Todo commit deve ser estruturado da seguinte forma:
  <br>
  `{tipo}: {mensagem}`
  
  ### Regras gerais:
  >* Usar sempre letras minúsculas.
  >* Usar sempre o padrão tipo-mensagem..
  >* Usar somente um dos tipos listados abaixo.
  
  ### Boas práticas (opcional mas fortemente encorajado):
  >* Reduzir o máximo possível a mensagem do commit.
  >* Procurar usar sempre verbos no infinitivo (Ex: `arrumar`, `implementar`, `criar`), a mensagem precisa indicar `o que o commit vai fazer caso seja aplicado`
  
  ### Tipos de commit aceitáveis:
  
  * `feat:` - Usado para indicar a introdução de uma feature nova na base de código do projeto.
  * `fix:` - Usado para alterações em códigos já existentes, com a finalidade de resolver um erro.
  * `test:` - Usado para indicar criação/alteração/remoção de código de testes.
  * `refactor:` - Usado quando há uma refatoração da estrutura do projeto, ou refatoração de código, se diferencia do fix por não alterar lógica/funcionamento da aplicação.
  * `chore:` - Similar ao refactor, mas ao invés de estrutura de arquivos, é usado para alterações que influenciam construção, dependências e repositórios.
  * `docs:` - Usado quando há alterações em README, wiki, documentação ou backup do banco de dados.
  * `ci:` - Usado para indicar alterações nos arquivos de configuração de CI.
  * `misc:` - Use este type somente quando nenhum dos outros se aplicar ao seu commit.    
  
  ### Exemplos de commit:
  
  - `feat: criar componente gráfico de barras`
  - `fix: arrumar import spring cloud`
  - `refactor: organizar services em subpastas`
  
</details>

<br>

## 🚀 Regras de Pull Request

<details>
  <summary>Detalhes:</summary>
  <br>
  O Pull Request (PR) deve sempre ser criado assim que uma task for finalizada, com o objetivo de integrar a solução desenvolvida com as branches permanentes.

  ### Regras:

  >* Todo PR deve ser revisado e aprovado por pelo menos um desenvolvedor da equipe antes do merge ser acionado.
  >* Com exceção dos PRs criados a partir de uma branch do tipo `hotfix`, todos os PRs devem conter uma descrição, explicando a feature desenvolvida, e a lógica por trás do código, para    facilitar o trabalho de quem for revisar.
  >* Todos os PRs precisam ser revisados em até no máximo `2 dias` após a sua criação.  

</details>

<br>

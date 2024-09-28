## Estratégias de Branches:

### Branches de Desenvolvimento:

A partir de 15/09, foi combinado que todas as branches devem ter o nome de acordo com o nome das tasks no Jira. Exemplo:

Uma task de código `BYTE-999`, chamada `Taskzinha de Back Bonitinha do LeLeco` 🐶 teria sua branch chamada `BYTE-999-taskzinha-de-back-bonitinha-do-leleco`.

### Manutenção do README.md:

A partir de 23/09, ficou definido que manutenções nos READMEs principais do projeto devem ser feitas na branch main. Para isso, é importante avisar os colegas que o arquivo está sendo alterado.

## Estratégias de Commits:

A partir de 15/09, foi combinado que todos os commits deveriam começar com a tag semântica dos [commits convencionais](https://www.conventionalcommits.org/pt-br/v1.0.0-beta.4/#especifica%C3%A7%C3%A3o) (feat, fix, docs,...), seguido de uma mensagem descritiva do que o commit faz, em português, com o verbo no infinitivo. Os commits podem ser linkados à task do Jira ou não, isso fica a critério do desenvolvedor. Exemplo:

Um commit de uma adição de um método de transformação de dados de um dataframe, teria 3 opções:
1. `feat: Adicionar método de transformação de dados do dataframe`
2. `:feat: Adicionar método de transformação de dados do dataframe`
3. `BYTE-999 feat: Adicionar método de transformação de dados do dataframe`
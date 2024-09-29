# Estratégias de Branches:

## Branch main:

Branch raiz. A partir de 15/09, ficou definido que nenhum commit de **desenvolvimento** deveria ser feito diretamente na branch `main`. Essa é a branch principal do repositório.

## Branch dev:

Branch baseada na branch `main`. A partir de 15/09, ficou definido que nenhum commit de **desenvolvimento** deveria ser feito diretamente na branch `dev`. Essa é a branch de desenvolvimento contínuo do projeto. Serve como uma versão de integração, onde todas as branches de desenvolvimento são unificadas e verificadas antes de serem mergeadas na branch main. Ao final, ela deve ser mergeada na branch main.

## Branches de Desenvolvimento:

Branches baseadas na branch dev. A partir de 15/09, ficou definido que todas as branches de **desenvolvimento** devem ter o nome de acordo com o nome das tasks no Jira. Ao final, elas deves ser mergeadas na branch dev. Exemplo:

Uma task de código `BYTE-999`, chamada `Taskzinha de Back Bonitinha do LeLeco` 🐶 teria sua branch chamada `BYTE-999-taskzinha-de-back-bonitinha-do-leleco`.

## Manutenção do README.md:

A partir de 23/09, ficou definido que manutenções nos READMEs principais do projeto devem ser feitas na branch main. Para isso, é importante avisar os colegas que o arquivo está sendo alterado.

## Abertura de Pull Requests:

A partir de 15/09, ficou definido que os Pull Requests (PRs) devem ser revisados por pelo menos um membro do grupo. Exceção: Pull Requests que sobre tasks feitas em pair não precisam de revisão.

# Estratégias de Commits:

A partir de 15/09, foi combinado que todos os commits deveriam começar com a tag semântica dos [commits convencionais](https://www.conventionalcommits.org/pt-br/v1.0.0-beta.4/#especifica%C3%A7%C3%A3o) (feat, fix, docs,...), seguido de uma mensagem descritiva do que o commit faz, em português, com o verbo no infinitivo. Os commits podem ser linkados à task do Jira ou não, isso fica a critério do desenvolvedor. Exemplo:

Um commit de uma adição de um método de transformação de dados de um dataframe, teria 3 opções:
1. `feat: Adicionar método de transformação de dados do dataframe`
2. `:feat: Adicionar método de transformação de dados do dataframe`
3. `BYTE-999 feat: Adicionar método de transformação de dados do dataframe`
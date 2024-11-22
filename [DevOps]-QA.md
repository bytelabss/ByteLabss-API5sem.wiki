# Oque é o QA

A finalidade do processo de QA (Quality Assurance, ou Garantia de Qualidade), no contexto de desenvolvimento de software, asegurar a qualidade e as funcionalidades do produto final. Esse processo pode conter diversas camadas, sendo elas, algumas destinadas à detectar e corrigir erros, melhorar a funcionalidade e assegurar que o sistema atenda aos requisitos definidos, evitando problemas que poderiam impactar a experiência do usuário ou até mesmo comprometer a integridade dos dados ou o aceite do produto final pelo cliente.

# Qual foi a abordagem da equipe?

Foram abordadas diversas tecnicas de garantia e controle de qualidade durante o desenvolvimento desse projeto. Essas adoções seram bem abordados no decorrer desse texto e em suas páginas específicas.

Para garantir a consistência do código produzido pela equipe adotamos tecnicas de análise estática de código, continus integration (CI), rastreio de requisito e estabelecemos regras de desenvolvimentoo.

Para garantirmos a consistência do produto final, adotamos duas camadas diferentes de testes antes de realizamos o processo de deploy, sendo essas camadas testes unitários e testes de integração

# Análise estática de código

## Testes Unitários
Objetivo: Verificar o funcionamento correto de componentes individuais, como funções, métodos ou módulos. Os testes unitários focam nas menores partes do sistema, testando-as isoladamente.

## Testes de Integração
Objetivo: Verificar a interação entre diferentes módulos ou unidades de código, garantindo que eles funcionem corretamente quando integrados.

# Continus Integration
Foi elaborada e implementada uma abordagem de CI para cada um dos repositórios que compem esse projeto, mais detalhes podem ser vistos na [wiki de CI](https://github.com/bytelabss/ByteLabss-API5sem/wiki/%5BDevOps%5D-CI).

Nossa abordagem de CI visa rodar toda a bateria de testes do projeto de forma controlada, para assim garantirmos a consistencia o projeto, além disso, nossa pipeline também integra os processos de compilação e deploy, para garantir a coesão do produto final.

# Requirements Tracking
Elaboramos uma bordagem de rastreio de requisitos para podermos ter o controle sobre como nossas modificações no código fonte afetavam os requisitos levantados pelo cliente, e para obter mais detalhes sobre essa estrategia, pode ser consultar a [wiki de Requirements Tracking](https://github.com/bytelabss/ByteLabss-API5sem/wiki/%5BDevOps%5D-Requirements-Tracking).

Os requisitos podem ser localizados tanto no GitHub quanto no Jira por meio das tags quer referenciam cada um dos requisitos, por exemplo, um requisito qualquer de tag "ABC" pode ter os commits que afetam esse requisito localizados a parte de uma pesquesa pela tag, nesse caso, "ABC".

# Regras de Desenvolvimento
Estabelecemos padrões de desenvolvimento para orientar os desenvolvedore da equipe no decorrer do projeto, afim de termos uma padronização das implementações que foram feitas no decorrer do projeto. 

## convencionamento de commits
Os commits no projeto deveram seguiro padrão `{Tipo}:{mensagem}` conforme mostrado no exemplo a seguir

Um commit para uma mudança onde foi feita a implementação do e um get de usuário teria aproximadamente o seguinte modelo:
<br>
  `feat: get de usuarios`

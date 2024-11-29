# Oque é o QA

A finalidade do processo de Quality Assurance, ou Garantia de Qualidade, no contexto de desenvolvimento de software, asegurar a qualidade e as funcionalidades do produto final. Esse processo pode conter diversas camadas, sendo elas, algumas destinadas à detectar e corrigir erros, melhorar a funcionalidade e assegurar que o sistema atenda aos requisitos definidos, evitando problemas que poderiam impactar a experiência do usuário ou até mesmo comprometer a integridade dos dados ou o aceite do produto final pelo cliente.

# Qual foi a abordagem da equipe?

Foram abordadas diversas tecnicas de garantia e controle de qualidade durante o desenvolvimento desse projeto. Essas adoções seram bem abordados no decorrer desse texto e em suas páginas específicas.

Para garantir a consistência do código produzido pela equipe adotamos tecnicas de análise estática de código, continus integration (CI), rastreio de requisito e estabelecemos regras de desenvolvimentoo.

Para garantirmos a consistência do produto final, adotamos duas camadas diferentes de testes antes de realizamos o processo de deploy, sendo essas camadas testes unitários e testes de integração.

Após deliberação com o cliente e a equipe, foram adotadas algumas métricas principais para garantir a qualidade do produto, sendo elas a cobertura de código (em %) e a taxa de aprovação dos testes implementados.

# Análise estática de código

## Code coverage

Code coverage (ou cobertura de código) é uma métrica usada no desenvolvimento de software para medir a quantidade de código fonte que é executada durante os testes automatizados. Ela indica a eficácia dos testes em verificar o comportamento do código.

Vale resaltar que nem 100% do código precisa ser executado para que termos um resultado satifatório nessa métrica, pois muitas vezes trechos como tratativas de erro e outras pequenas especifidades são menos importantes para garantirmos a eficiencia do código doque funções ou trechos que sejam diretamente ligados às regras de negócio do aplicação.

### Back-end
![WhatsApp Image 2024-11-22 at 20 34 44](https://github.com/user-attachments/assets/ec633e02-cc2a-4e8b-83e1-bd4b8468a4b2) 

### Front-end
![4dd49ab0-4bf4-4981-9872-499057dd6de9](https://github.com/user-attachments/assets/33ee4049-c5de-4c6d-a770-17075fe9eb29)



<details>

### Testes Unitários
Objetivo: Verificar o funcionamento correto de componentes individuais, como funções, métodos ou módulos. Os testes unitários focam nas menores partes do sistema, testando-as isoladamente.

### Testes de Integração
Objetivo: Verificar a interação entre diferentes módulos ou unidades de código, garantindo que eles funcionem corretamente quando integrados.

</details>

## Test approval ratio (TAR)
TAR é uma métrica usada no desenvolvimento de software, especialmente em testes, para medir a eficiência dos testes em identificar problemas no sistema. Ele representa a relação entre a quantidade de testes que passaram (ou foram aprovados) em relação ao total de testes executados.

Foi estabelecido que que 100% dos testes deveriam ser abrovados entre cada deply, para assim garantir a coesão do produto final, além disso, os Pull-Requests não deveriam ainfluenciar no TAR de outros drivers já implementados.

# Análises da equipe

## Contribuições por Desenvolvedor

 Essa métrica pode ser utilizada para medir a quantia de entregas de cada membro da equipe ao longo do desenvolvimento do projeto, segue exemplo:

![image](https://github.com/user-attachments/assets/210a84c7-bc0f-4fdf-bc47-8b86513f820b)

## Gestão das sprints

O burndown é uma ferramenta utilizada em metodologias ágeis, como Scrum, para visualizar o progresso de um projeto ou sprint ao longo do tempo. Ele geralmente é representado como um gráfico, que mostra o quanto de trabalho ainda precisa ser concluído para alcançar o objetivo.

Essa métrica pode auxiliar a equipe de qualidade e basear suas escolhas e onde focar seus esforçoes para tomar deciçoes qundo relacionado ao planejamento das sprints e das atividades da equipe.

### Burndown

Esse gráfico trás o exemplo de uma sprint bem planejada, onde pode-se ver que a equipe teve tempo suficiente durante o decorrer da sprint para poder trabalhar no desenvolvimento tanto de suas tasks quanto da implementação dos testes telacionadas a elas.

![image](https://github.com/user-attachments/assets/2ed7f337-ee29-48d5-b584-2e7f58de200b)


### Burndown não ok

Já esse é o exemplo de um gráfico que mostra que o planejamento das atividades foi problemático e passou por mudanças.
![371893358-3eb6fd4b-d2e0-499d-a6da-fbd63a167556](https://github.com/user-attachments/assets/f77cb4f9-22d7-44de-9558-88c6ae1a5b9e)



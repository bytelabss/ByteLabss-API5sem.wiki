# Escolha da ferramenta

<p align="justify">
Para o versionamento do banco de dados desse projeto, foi escolhido o Flyway. O Flyway é uma ferramenta de código aberto que permite a migração de banco de dados de forma simples e consistente. Ele é baseado em scripts SQL puros e não requer a instalação de uma ferramenta adicional.

</p>

<details>
    <summary>Detalhes sobre a escolha do Flyway:</summary>

<p align="justify">

Ele foi escolhido pelos seguintes motivos:

</p>

<ul>
    <li align="justify"><strong>Simplicidade</strong>: O Flyway é uma ferramenta simples e fácil de usar. Ele não requer a instalação de um servidor adicional e pode ser facilmente integrado ao processo de build e deploy.</li>
    <li align="justify"><strong>Suporte ao MySQL</strong>: O Flyway suporta vários bancos de dados, incluindo MySQL, que é o banco de dados utilizado nesse projeto.</li>
    <li align="justify"><strong>Familiaridade da equipe com SQL</strong>: A equipe de desenvolvimento já está familiarizada com SQL, o que facilita a criação e manutenção dos scripts de migração.</li>
    <li align="justify"><strong>Integração com o CI via GitHub Actions</strong>: O Flyway pode ser facilmente integrado ao processo de CI/CD via GitHub Actions, o que permite a execução automática dos scripts de migração.</li>
    <li align="justify"><strong>Integração via Maven</strong>: O Flyway pode ser facilmente integrado ao projeto Java via Maven, por meio das dependências e plugins necessários. Isso facilita a execução dos scripts de migração durante o desenvolvimento e o deploy.</li>
    <li align="justify"><strong>Controle de versões via Git</strong>: Os scripts foram guardados em um submódulo do repositório de backend, o que facilita o controle de versões e a colaboração entre os membros da equipe, além de garantir a consistência dos scripts de migração, a organização deles e facilitar a documentação das alterações.</li>
</ul>
</details>

# Passos para a configuração do Flyway

<p align="justify">

Para configurar o Flyway no projeto, foram seguidos os seguintes passos:

</p>

<details>
    <summary>1. Adicionar as dependências do Flyway no arquivo `pom.xml` do projeto Java:</summary>

```xml
    <dependencies>
        <dependency>
            <groupId>org.flywaydb</groupId>
            <artifactId>flyway-core</artifactId>
            <version>10.20.1</version>
        </dependency>

        <dependency>
            <groupId>org.flywaydb</groupId>
            <artifactId>flyway-mysql</artifactId>
            <version>10.20.1</version>
        </dependency>
    </dependencies>

    <build>
        <resources>
            <resource>
                <directory>src/main/resources</directory>
                <includes>
                    <include>**/*.sql</include>
                    <include>**/*.*</include>
                </includes>
            </resource>
        </resources>

        <plugin>
            <groupId>org.flywaydb</groupId>
            <artifactId>flyway-maven-plugin</artifactId>
            <version>10.20.1</version>
            <configuration>
                <url>jdbc:mysql://localhost:3306/dataviz_bytelabss</url>
                <user>userapp</user>
                <password>admin123</password>
                <locations>
                    <location>classpath:/db/migration/migrations</location>
                </locations>
            </configuration>
        </plugin>
    </build>
```
</details>

<details>
    <summary>2. Criar a estrutura de diretórios para os scripts de migração:</summary>
    <ul>
        <li align="justify">Dentro do repositório <a href="https://github.com/bytelabss/backend-spring-API5">backend-spring-API5</a>, foi criado um submódulo apontando para o repositório <a href="https://github.com/bytelabss/database-API5">database-API5</a>, na pasta <code>src/main/resources/db/migration/migrations</code>, onde os scripts de migração foram armazenados. Se esses arquivos não estiverem aparecendo, é necessário executar o comando <code>git submodule update --init</code> para clonar o repositório de scripts de migração.</li>
        <li align="justify">Dentro de <code>migrations</code>, no repositório <a href="https://github.com/bytelabss/database-API5">database-API5</a>, foram criados os scripts de migração, seguindo o padrão de nomenclatura do Flyway: <code>V&lt;VERSION&gt;__&lt;NAME_DESCRIPTION&gt;.sql</code>. Por exemplo: <code>V1__Create_table_users.sql</code> ou <code>V2__Insert_into_users.sql</code>.</li>
    </ul>
</details>
<details>
    <summary>3. Ter o banco de dados MySQL instalado e configurado:</summary>
    <ul>
    <li align="justify">O banco de dados MySQL foi instalado localmente e configurado com as credenciais <code>userapp</code>@<code>localhost</code> e senha <code>admin123</code>.</li>
    <li align="justify">O banco de dados <code>dataviz_bytelabss</code> foi criado manualmente no MySQL.</li>
    </ul>
</details>
<details>
    <summary>4. Executar projeto Java para que o Flyway execute os scripts de migração automaticamente.</summary>
    <ul>
    <li align="justify">Para executar a migração pelo Maven, é importante que os scripts de migração sejam compilados corretamente na pasta <code>target/classes/db/migration/migrations</code>. Para isso, é necessário executar o comando <code>mvn clean install</code> antes de executar o projeto Java.</li>
    <li align="justify">Ao executar o projeto Java pela primeira vez, o Flyway verifica se há uma tabela chamada <code>flyway_schema_history</code> dentro do banco de dados. Se ela não existir, ela é criada e, a partir dela, é possível que ele identifique quais são os scripts de migração pendentes para executá-los automaticamente.</li>
    <li align="justify">Os scripts de migração são executados em ordem crescente de versão, ou seja, o Flyway executa primeiro os scripts com versão menor e, em seguida, os scripts com versão maior.</li>
    </ul>
</details>
<details>
    <summary>5. Verificar se os scripts de migração foram executados com sucesso:</summary>
    <ul>
    <li align="justify">Após a execução do projeto Java, é possível verificar se os scripts de migração foram executados com sucesso consultando a tabela <code>flyway_schema_history</code> no banco de dados. Essa tabela contém informações sobre os scripts de migração executados, como a versão, a descrição, a data de execução, o autor da migração, entre outras.</li>
    </ul>
</details>


# Comando úteis do Flyway

- `mvn flyway:info`: Exibe informações sobre os scripts de migração que foram executados e os que ainda estão pendentes.

- `mvn flyway:migrate`: Executa os scripts de migração que ainda estão pendentes.

- `mvn flyway:repair`: Corrige a tabela `flyway_schema_history` caso ela esteja corrompida.

- `mvn flyway:clean`: Remove todos os objetos do banco de dados criados pelo Flyway.

- `mvn flyway:validate`: Valida os scripts de migração em busca de erros.

- `mvn flyway:baseline`: Cria uma linha de base para o banco de dados existente. Isso é útil quando o banco de dados já existe e não possui a tabela `flyway_schema_history`.

Para mais informações sobre os comandos do Flyway, consulte a [documentação oficial](https://documentation.red-gate.com/fd/maven-goal-184127408.html)

# Passos para execução dos scripts de migração

1. Clone o repositório [backend-spring-API5](https://github.com/bytelabss/backend-spring-API5);
2. Execute o comando `git submodule update --init` para clonar o repositório de scripts de migração;
3. Execute o comando `mvn clean install` para compilar os scripts de migração;
4. Execute o projeto Java para que o Flyway execute os scripts de migração automaticamente: `mvn spring-boot:run`.

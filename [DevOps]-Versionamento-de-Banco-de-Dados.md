# O que é versionamento de banco de dados?

<p align="justify">
O versionamento de banco de dados é o processo de controlar e gerenciar as alterações no esquema do banco de dados ao longo do tempo. Ele permite que as alterações no banco de dados sejam rastreadas, documentadas e revertidas, se necessário. O versionamento de banco de dados é uma prática recomendada para garantir a consistência e a integridade dos dados, bem como facilitar a colaboração entre os membros da equipe de desenvolvimento.
</p>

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
    <profiles>
        <profile>
        <!-- Perfil de produção -->
            <id>production</id>
            <properties>
                <spring.profiles.active>production</spring.profiles.active>
                <flyway.url>jdbc:mysql://localhost:3306/dataviz_bytelabss</flyway.url>
                <flyway.user>userapp</flyway.user>
                <flyway.password>admin123</flyway.password>
                <flyway.locations>classpath:/db/migration/migrations/commons</flyway.locations>
            </properties>
            <activation>
                <activeByDefault>true</activeByDefault>
            </activation>
        </profile>

        <!-- Perfil de teste -->
        <profile>
            <id>test</id>
            <properties>
                <spring.profiles.active>test</spring.profiles.active>
                <flyway.url>jdbc:mysql://localhost:3307/test_db</flyway.url>
                <flyway.user>userapp</flyway.user>
                <flyway.password>admin123</flyway.password>
                <flyway.locations>classpath:/db/migration/migrations,classpath:/db/migration/migrations/commons</flyway.locations>
            </properties>
        </profile>
    </profiles>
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

# Perfis dentro do Flyway

Foram criados alguns perfis dentro do Flyway: `production` e `test`, com possibilidade da criação de mais inúmeros. Eles foram criados com o intuito da separação dos scripts de teste de carga dos scripts de criação das tabelas para produção. Na prática, essa separação foi feita dentro do `pom.xml` e dentro do repositório [database-API5](https://github.com/bytelabss/database-API5):

- Pasta `migrations`: arquivos que vão rodar somente no perfil test
- Pasta `commons`: arquivos que vão rodar no perfil production e no perfil test

# Comando úteis do Flyway

- `mvn flyway:info -Pproduction` ou `mvn flyway:info -Ptest`: Exibe informações sobre os scripts de migração que foram executados e os que ainda estão pendentes.

- `mvn flyway:migrate -Pproduction` ou `mvn flyway:migrate -Ptest`: Executa os scripts de migração que ainda estão pendentes.

- `mvn flyway:repair -Pproduction` ou `mvn flyway:repair -Ptest`: Corrige a tabela `flyway_schema_history` caso ela esteja corrompida.

- `mvn flyway:clean -Pproduction` ou `mvn flyway:clean -Ptest`: Remove todos os objetos do banco de dados criados pelo Flyway.

- `mvn flyway:validate -Pproduction` ou `mvn flyway:validate -Ptest`: Valida os scripts de migração em busca de erros.

- `mvn flyway:baseline -Pproduction` ou `mvn flyway:baseline -Ptest`: Cria uma linha de base para o banco de dados existente. Isso é útil quando o banco de dados já existe e não possui a tabela `flyway_schema_history`.

Para mais informações sobre os comandos do Flyway, consulte a [documentação oficial](https://documentation.red-gate.com/fd/maven-goal-184127408.html)

# Passos para execução dos scripts de migração

1. Clone o repositório [backend-spring-API5](https://github.com/bytelabss/backend-spring-API5);
2. Execute o comando `git submodule update --init` para clonar o repositório de scripts de migração;

## Banco de dados de Produção
1. Execute o comando `mvn clean install` para compilar os scripts de migração;
2. Execute o projeto Java para que o Flyway execute os scripts de migração automaticamente: `mvn spring-boot:run -Pproduction` ou `mvn spring-boot:run`.

## Banco de dados de Teste
1. Execute o comando `mvn clean install -Dspring.profiles.active=test` (foi a única coisa que eu não consegui amarrar aos perfis) para compilar os scripts de migração;
2. Execute o projeto Java para que o Flyway execute os scripts de migração automaticamente: `mvn spring-boot:run -Ptest`.

# Padrão de nomenclatura dos scripts de migração

Os scripts de migração devem seguir o seguinte padrão de nomenclatura:

`V{número da versão}__{ação que o arquivo está fazendo}_{nome da tabela}.sql`

# Como registrar e recuperar versões de scripts de migração

## Registrar versões de scripts de migração

Para registrar pontos importantes no histórico de migração, considerando que os scripts de migração estão no repositório [database-API5](https://github.com/bytelabss/database-API5), basta criar uma nova tag no repositório de scripts de migração.

Por exemplo, para registrar a versão final da sprint 1, basta criar uma nova tag no repositório [database-API5](https://github.com/bytelabss/database-API5) com `git tag -a sprint1 -m "Sprint 1 finalizada"` e `git push --tags`.

## Recuperar versões de scripts de migração

Para recuperar versões específicas de scripts de migração, basta fazer o checkout da tag correspondente no repositório [backend-spring-API5](https://github.com/bytelabss/backend-spring-API5). 

```
cd src/main/resources/db/migration/migrations
git checkout sprint1
cd ../../../../..
mvn flyway:clean
mvn clean install -Ptest
mvn spring-boot:run
```
Se precisar subir as alterações de volta para o repositório do backend, basta apontar ele para essa tag e fazer o push.

```
git add src/main/resources/db/migration/migrations
git commit -m "Apontando para a tag sprint1"
git push
```



# Testes de integração

Os testes de integração são uma parte fundamental no processo de desenvolvimento de software, pois garantem que diferentes módulos ou componentes de um sistema funcionem corretamente quando integrados.

## BackEnd
* **Framework utilizado:** JUnit
* **Quem deve criar os testes de integração:**  A implementação dos testes de integração deve ser, idealmente, responsabilidade de um papel especifico dentro do time, o de tester. Isso se deve a uma série de razões.
1. O tester tem um conhecimento mais profundo sobre o funcionamento interno do código, suas dependências e o comportamento esperado.
2. O conhecimento detalhado permite que ele identifique de forma mais eficiente os pontos críticos de integração e os possíveis problemas que podem surgir quando o módulo interage com outras partes do sistema. 
3. O tester pode criar testes mais específicos e direcionados, que garantam que as funcionalidades estejam funcionando conforme o esperado.

* **Como criar os testes de integração:**
  * **Testes locais** <br>
    * As classes de testes de integração devem ser criados no package: "fatec.bytelabss.api.testesIntegracao"
    * A nomenclatura das classes deve ser a seguinte: prefixo com uma descrição + IntegrationTests

     <div align="center">
        <img src="https://github.com/user-attachments/assets/2c916d03-dd50-4dac-af0d-0d9ff1d90854"/>
     </div>
 
    * Assinalar a classe com o @SpringBootTest e @ActiveProfiles("test") para utilização dos properties de teste e criar os métodos de teste assinalado com o @Test 

    * Nomenclatura dos métodos de testes: "test" + Resumo da funcionalidade testada

    <div align="center">
        <img src="https://github.com/user-attachments/assets/98b9664b-b455-458f-92b4-2eeb19b00849"/>
    </div>

    * Injetar o service e chamar o método a ser testado

    <div align="center">
        <img src="https://github.com/user-attachments/assets/16773632-914e-4138-b3b2-caae0e51988f"/>
    </div>

    * Rodar os testes e verificar se passam

    <div align="center">
        <img src="https://github.com/user-attachments/assets/2042d7b9-367d-4ad5-b11e-8d9266058bfa"/>
    </div>


    * O arquivo properties utilizado nos testes é o seguinte:

    <div align="center">
        <img src="https://github.com/user-attachments/assets/d131fee3-5ec1-4a57-95f9-ab0c7dc8167a"/>
    </div>

    * Os arquivos de migration necessários para rodar os testes ficam no seguinte caminho:

    <div align="center">
        <img src="https://github.com/user-attachments/assets/7abfcf2d-aea6-4434-835d-594c855b37cd"/>
    </div>


  * **Testes rodando no pipeline do CI** <br>
    * Após a criação do teste de integração é necessário subir essa alteração para o repositório para ser versionado. 
    * Os testes rodam em todo novo PR aberto para a branch dev
    * O pipeline do CI roda todos os testes de integração criados e só autoriza o merge se todos os testes passarem


    <div align="center">
        <img src="https://github.com/user-attachments/assets/99e9fc53-9dcf-4494-885f-f5ac2d08080d"/>
    </div>

    * Ao criar um novo teste de integração, antes de subir o PR devemos verificar se o repositório de versionamento com as tabelas e registros está corretamente configurado com os scripts de criação de tabelas novas e inserção de registros para rodar corretamente os testes de integração. 
Link repositório de versionamento do banco de dados: https://github.com/bytelabss/database-API5/tree/main/migrations

    * Para saber mais sobre o versionamento do banco acesse: https://github.com/bytelabss/ByteLabss-API5sem/wiki/%5BDevOps%5D-Versionamento-de-Banco-de-Dados

## Front end
* **Framework utilizado:** Vitest

* **Como criar os testes de integração:**
  * **Testes locais** <br>
    * As classes de testes de integração devem ser criados no package: "src/components/__tests__"
    * A nomenclatura das classes deve ser a seguinte: prefixo com uma descrição .tests.js

     <div align="center">
        <img src="https://github.com/user-attachments/assets/63544c30-cf27-4467-8d22-c5fe9deb74c9"/>
     </div>
 
    * As classes de testes devem ter uma descrição do que estão testando

    <div align="center">
        <img src="https://github.com/user-attachments/assets/82e66178-393e-476c-89d9-079b06d77a84"/>
    </div>

    * Os testes devem testar ao menos duas unidades de código diferentes, como no exemplo abaixo em que testamos a chamada da função fetchData quando a rotina de ordenação é chamada na tabela do front end

    <div align="center">
        <img src="https://github.com/user-attachments/assets/c8487495-0fae-456e-8f25-3b5324bf14d6"/>
    </div>

    * Rodar os testes e verificar se passam com o comando npx vitest run

    <div align="center">
        <img src="https://github.com/user-attachments/assets/5efe532f-4a9f-4599-bcd3-b240b0097b85"/>
    </div>










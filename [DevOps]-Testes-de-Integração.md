# Testes de integração

Os testes de integração são uma parte fundamental no processo de desenvolvimento de software, pois garantem que diferentes módulos ou componentes de um sistema funcionem corretamente quando integrados.

## BackEnd
* **Framework utilizado:** JUnit
* **Quem deve criar os testes de integração:**  A implementação dos testes de integração deve ser, idealmente, responsabilidade do próprio desenvolvedor que criou a rotina ou módulo que será testado. Isso se deve a uma série de razões.
1. O desenvolvedor que implementa a rotina tem o conhecimento mais profundo sobre o funcionamento interno do código, suas dependências e o comportamento esperado.
2. O conhecimento detalhado permite que ele identifique de forma mais eficiente os pontos críticos de integração e os possíveis problemas que podem surgir quando o módulo interage com outras partes do sistema. 
3. O desenvolvedor pode criar testes mais específicos e direcionados, que garantam que as funcionalidades estejam funcionando conforme o esperado.

* **Como criar os testes de integração:**
  * **Testes locais** <br>
    * As classes de testes de integração devem ser criados no package: "fatec.bytelabss.api.testesIntegracao"
    * A nomenclatura das classes deve ser a seguinte: Nome do service que pretende-se testar + IntegrationTests

     <div align="center">
        <img src="https://github.com/user-attachments/assets/bd990339-4172-4b7f-a5fb-5b94f37bee83"/>
     </div>
 
    * Assinalar a classe com o @SpringBootTest e criar os métodos de teste assinalado com o @Test 

    * Nomenclatura dos métodos de testes: "test" + Resumo da funcionalidade testada

    <div align="center">
        <img src="https://github.com/user-attachments/assets/92e52996-0313-4d60-ae62-2047f03b14b8"/>
    </div>

    * Injetar o service e chamar o método a ser testado

    <div align="center">
        <img src="https://github.com/user-attachments/assets/16773632-914e-4138-b3b2-caae0e51988f"/>
    </div>

    * Rodar os testes e verificar se passam

    <div align="center">
        <img src="https://github.com/user-attachments/assets/2042d7b9-367d-4ad5-b11e-8d9266058bfa"/>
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









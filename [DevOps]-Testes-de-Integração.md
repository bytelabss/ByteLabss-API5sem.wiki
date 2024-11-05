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

    <div align="center">
        <img src="https://github.com/user-attachments/assets/bd990339-4172-4b7f-a5fb-5b94f37bee83"/>
    <div>

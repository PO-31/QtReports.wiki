# groupFooter

`<groupFooter>` - дочерний тег тега [group](https://github.com/PO-31/QtReports/wiki/group-tag), в котором находятся элементы, отображаемые в конце группы.

Содержимое описывается с помощью тега band.

## Пример использования      

     <groupFooter>

       <band height="40">

         <textField>

           <reportElement x="0" y="0" width="100" height="30" />

           <textFieldExpression class="QString">

             <![CDATA[$F{group_name}]]>

           </textFieldExpression>

         </textField>

       </band>

     </groupFooter>
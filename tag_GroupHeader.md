# groupHeader

`<groupHeader>` - дочерний тег тега [group](https://github.com/PO-31/QtReports/wiki/group-tag), в котором находятся элементы, отображаемые в начале группы.

Содержимое описывается с помощью тега band.

## Пример использования      

     <groupHeader>

         <band height="37">

           <textField>

             <reportElement x="33" y="0" width="100" height="30" />

             <textFieldExpression class="QString"><![CDATA[$F{group_name}]]></textFieldExpression>

           </textField>

         </band>

     </groupHeader>
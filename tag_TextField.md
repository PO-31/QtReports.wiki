# TextField

`<textField>` - в отличие от статических текстовых <staticText> элементов, которые не изменяют содержание их текста, 
текстовые поля имеют ассоциированное выражение, которое вычисляется с каждой итерацией в источнике данных, чтобы 
получить текстовое содержимое, которое будет отображаться.

## Атрибуты

 ### Необязательные

 - `pattern` -
 - `isBlankWhenNull` -  (значения: true,false)
 - `isStretchWithOverflow` (значения: true,false; по умолчанию - false)
 - `evaluationTime` (значения: Now,Report,Page,Column,Group,Band,Auto; по умолчанию - Auto)

## Пример использования

     <textField>

        <reportElement x="220" y="20" width="100" height="200" />

        <textFieldExpression class="QString">

          <![CDATA[$P{title}]]>

        </textFieldExpression>

      </textField>

## Связанные теги

### Родительский элемент

<[Band](https://github.com/PO-31/QtReports/wiki/Band-tag)>

### Дочерние элементы:

<[reportElement](https://github.com/PO-31/QtReports/wiki/ReportElement-tag)>

<[textElement](https://github.com/PO-31/QtReports/wiki/textElement-tag)>

<[textFieldExpression](https://github.com/PO-31/QtReports/wiki/Text-Field-Expression-tag)>

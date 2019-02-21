# TextFieldExpression

`<TextFieldExpression>` - текстовое поле может возвращать значения только ограниченного диапазона перечисленных
классов следующим образом:

- `Boolean`
- `Byte`
- `Date`
- `Timestamp`
- `Time`
- `Double`
- `Float`
- `Integer`
- `Long`
- `Short`
- `BigDecimal`
- `Number`
- `String` (По умолчанию)

## Атрибуты

`class` - класс для значений текстового поля.

## Пример использования

      <textFieldExpression class="QString">

          <![CDATA[$P{title}]]>

      </textFieldExpression>
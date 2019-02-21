# groupExpression

`<groupExpression>` - дочерний тег тега [group](https://github.com/PO-31/QtReports/wiki/group-tag), устанавливающий поле, по которому будет происходить группировка.

Является обязательным тегом при использовании группировки. Внутри с помощью CDATA описывается поле, по которому будет происходить группировка.

## Пример использования      

        <groupExpression>

            <![CDATA[$F{group_name}]]>

        </groupExpression>
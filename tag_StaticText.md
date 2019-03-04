# StaticText (парный)

`<staticText>` - постоянный текст, который не зависит от каких-либо источников данных.

## Пример использования

```xml
<staticText>
    <reportElement x="20" y="20" width="250" height="20" />
        <textElement textAlignment="Right" textVAlignment="Top" />
    <text><![CDATA[$P{i am staticText}]]></text>
</staticText>
```

## Связанные теги

### Родительский элемент

<[Band](https://github.com/PO-31/QtReports/wiki/Band-tag)>

### Дочерние элементы

<[reportElement/](https://github.com/PO-31/QtReports/wiki/ReportElement-tag)>
<[textElement/](https://github.com/PO-31/QtReports/wiki/textElement-tag)>
<[text](https://github.com/PO-31/QtReports/wiki/text-tag)><[/text](https://github.com/PO-31/QtReports/wiki/text-tag)>

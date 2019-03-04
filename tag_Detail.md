# Detail (парный)

Тег `detail` - блок, который является "телом" отчета. В данном блоке содержится основная информация для каждой записи в источнике данных. Может содержать несколько блоков `<band>`.

## Класс, реализующий тег Line:

 class Detail : public Section {

        public:
            Detail();
            ~Detail();
        private:

 };

## Примеры использования

```xml
<detail>
    <band height="400">
        <staticText>
            <reportElement x="380" y="0" width="200" height="20" />
            <text><![CDATA[Тест !!]]></text>
        </staticText>
        <textField>
            <reportElement x="220" y="20" width="100" height="200" />
            <textFieldExpression class="QString">
                <![CDATA[$P{title}]]>
            </textFieldExpression>
        </textField>
    </band>
</detail>
```
## Связанные теги

### Родительский элемент

<[report](https://github.com/PO-31/QtReports/wiki/Report-tag)>

### Дочерние элементы

<[band](https://github.com/PO-31/QtReports/wiki/Band-tag)>
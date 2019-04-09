# Summary (не реализован)

Тег Summary – Указывает заголовок для тега details, по которому можно щелкать для разворачивания/сворачивания информации.

## Атрибуты 
нет


## Пример использования
     <summary>
		<band height="40">
			<property name="summary.unit" value="pixel"/>
			<textField>
				<reportElement mode="Transparent" x="0" y="0" width="515" height="40" uuid="0f1bbacf-e1b5-4d67-98f5-602e866f3679">
					<property name="summary.unit.x" value="pixel"/>
					<property name="summary.unit.y" value="pixel"/>
					<property name="summary.unit.height" value="pixel"/>
					<property name="summary.unit.width" value="pixel"/>
				</reportElement>
				<box>
					<pen lineWidth="1.0"/>
				</box>
				<textFieldExpression><![CDATA["Summary"]]></textFieldExpression>
			</textField>
		</band>
	</summary>


## Связанные теги

### Родительский элемент

### Дочерние элементы
<[staticText](https://github.com/PO-31/QtReports/wiki/tag_TextField)>
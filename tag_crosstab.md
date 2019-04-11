# crossTab (не реализован)

Тег crossTab - это особый тип элемента отчета, который объединяет данные в двумерную сетку.

## Атрибуты

 ### Необязательные
 - `isRepeatColumnHeaders(true/false) ` – отображение заголовков колонок при переносе на следующую строку.

 - `isRepeatRowHeaders(true/false) ` – отображение заголовков строк при переносе на следующую строку.

 - `columnBreakOffset ` – указывает вертикальное пространство между разделами кросстаблицы, когда кросстаблица превышает ширину таблицы и два раздела отображаются на одной странице.

 - `runDirection` – указывается направление заполнения кросстаблицы.

 - `ignoreWigth(true/false)`– разрешение таблице бесконечно расширяться/или влево. Кросстаблицы будут отображаться поверх границы страницы. Используется в файлах, где возможно использование динамической ширины.


## Пример использования

       <crosstab>
	<reportElement x="200" y="0" width="360" height="60"/>
	<rowGroup name="dep_name" width="130">
		<crosstabRowHeader>
			<cellContents>
				<textField>
					<reportElement x="0" y="0" width="130" height="20"/>
					<textFieldExpression><![CDATA[$F{dep_name}]]></textFieldExpression>
				</textField>
			</cellContents>
		</crosstabRowHeader>
	</rowGroup>
	<columnGroup name="group_name" height="20">
		<crosstabColumnHeader>
			<cellContents>
				<textField>
					<reportElement x="0" y="0" width="30" height="20"/>
					<textFieldExpression><![CDATA[$F{group_name}]]></textFieldExpression>
				</textField>
			</cellContents>
		</crosstabColumnHeader>
	</columnGroup>
	<crosstabCell width="30" height="20">
		<cellContents>
			<textField>
				<reportElement x="0" y="0" width="30" height="20"/>
				<textFieldExpression><![CDATA[$F{stud_name}]]></textFieldExpression>
			</textField>
		</cellContents>
	</crosstabCell>
</crosstab>

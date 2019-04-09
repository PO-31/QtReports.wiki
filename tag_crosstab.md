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

       <crosstab columnBreakOffset="40" ignoreWidth="false">
			<reportElement mode="Opaque" x="0" y="0" width="1560" height="10" backcolor="#FEFFFF" uuid="261e4a5e-10ff-4206-be94-2147125a3514"/>
			<rowGroup name="pYear" width="1">
				<crosstabRowHeader>
					<cellContents backcolor="#FF3300" mode="Opaque"/>
				</crosstabRowHeader>
				<crosstabTotalRowHeader>
					<cellContents/>
				</crosstabTotalRowHeader>
			</rowGroup>
			<columnGroup name="metric_month" height="0">
				<crosstabColumnHeader>
					<cellContents/>
				</crosstabColumnHeader>
				<crosstabTotalColumnHeader>
					<cellContents/>
				</crosstabTotalColumnHeader>
			</columnGroup>
			<crosstabCell width="90" height="25">
				<cellContents backcolor="#FFFF00" mode="Opaque">
					<box topPadding="0" leftPadding="0" bottomPadding="0" rightPadding="0">
						<pen lineWidth="1.0" lineColor="#00FF00"/>
					</box>
					<textField>
						<reportElement mode="Transparent" x="0" y="0" width="90" height="25" isRemoveLineWhenBlank="true" uuid="9a7e8651-3afe-4dec-8c3b-998247423da8">
							<printWhenExpression><![CDATA[Boolean.FALSE]]></printWhenExpression>
						</reportElement>
						<textFieldExpression><![CDATA["blah"]]></textFieldExpression>
					</textField>
				</cellContents>
			</crosstabCell>
		</crosstab>

## Связанные теги

### Дочерние элементы:
<[textField](https://github.com/PO-31/QtReports/wiki/tag_TextField)>
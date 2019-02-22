* [band](https://github.com/PO-31/QtReports/wiki/tag_band)
* [CDATA](https://github.com/PO-31/QtReports/wiki/tag_CDATA)
* [detail](https://github.com/PO-31/QtReports/wiki/tag_Detail)
* [field](https://github.com/PO-31/QtReports/wiki/tag_Field)
* [Graphic Elements](https://github.com/PO-31/QtReports/wiki/tag_GraphicElement)
* [group](https://github.com/PO-31/QtReports/wiki/tag_Group)
* [image](https://github.com/PO-31/QtReports/wiki/tag_Image)
* [parameter](https://github.com/PO-31/QtReports/wiki/tag_Parameter)
* [queryString](https://github.com/PO-31/QtReports/wiki/tag_queryString)
* [report](https://github.com/PO-31/QtReports/wiki/tag_Report)
* [reportElement](https://github.com/PO-31/QtReports/wiki/tag_ReportElement)
* [staticText](https://github.com/PO-31/QtReports/wiki/tag_StaticText)
* [style](https://github.com/PO-31/QtReports/wiki/tag_Style)
* [text](https://github.com/PO-31/QtReports/wiki/tag_Text)
* [textFieldExpression](https://github.com/PO-31/QtReports/wiki/tag_TextFieldExpression)
* [textElement](https://github.com/PO-31/QtReports/wiki/tag_TextElement)
* [textField](https://github.com/PO-31/QtReports/wiki/tag_TextField)
* [title](https://github.com/PO-31/QtReports/wiki/tag_Title)
* [variable](https://github.com/PO-31/QtReports/wiki/tag_Variable)

***
## Примеры:

* Общая структура

`<report>`

    <style  name="Style1" … /> 

    <style  name="Style2" … />

    <title>

        <band>

            <staticText>

                <reportElement />

 	    <textElement />

	    <text></text>

	</staticText>

        </band>

    </title>

    <detail>

        <band>	
	
            <staticText>

	    <reportElement />

	    <textElement />

	    <text></text>

            </staticText>

        </band>

        <band>

            <staticText>

	    <reportElement />

	    <textElement />

	    <text></text>

            </staticText>

        </band>

    </detail>

`</report>`

* Вложенность тегов

`<report>`

	<style />	
 
	<title>

		<band>

			<staticText>

				<reportElement />

	    			<textElement />

	   			<text></text>

			</staticText>

		<band>

	</title>

	<detail>

		<band>

			<staticText>

				<reportElement />

	    			<textElement />

	   			<text></text>

			</staticText>

		<band>

	</detail>

`</report>`


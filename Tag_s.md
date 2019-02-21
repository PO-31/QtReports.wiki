* [Band](https://github.com/PO-31/QtReports/wiki/Band-tag)
* [CDATA](https://github.com/PO-31/QtReports/wiki/CDATA-tag)
* [Detail](https://github.com/PO-31/QtReports/wiki/Detail-tag)
* [field](https://github.com/PO-31/QtReports/wiki/field-tag)
* [Graphic Elements](https://github.com/PO-31/QtReports/wiki/Graphic-Elements-tag)
* [group](https://github.com/PO-31/QtReports/wiki/group-tag)
* [image](https://github.com/PO-31/QtReports/wiki/image-tag)
* [Parameter](https://github.com/PO-31/QtReports/wiki/Parameter-tag)
* [queryString](https://github.com/PO-31/QtReports/wiki/queryString-tag)
* [Report](https://github.com/PO-31/QtReports/wiki/Report-tag)
* [ReportElement](https://github.com/PO-31/QtReports/wiki/ReportElement-tag)
* [StaticText](https://github.com/PO-31/QtReports/wiki/StaticText-tag)
* [Style](https://github.com/PO-31/QtReports/wiki/Style-tag)
* [text](https://github.com/PO-31/QtReports/wiki/text-tag)
* [Text Field Expression](https://github.com/PO-31/QtReports/wiki/Text-Field-Expression-tag)
* [textElement](https://github.com/PO-31/QtReports/wiki/textElement-tag)
* [textField](https://github.com/PO-31/QtReports/wiki/textField-tag)
* [Title](https://github.com/PO-31/QtReports/wiki/Title-tag)
* [variable](https://github.com/PO-31/QtReports/wiki/variable-tag)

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


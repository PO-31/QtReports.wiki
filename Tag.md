* [band](https://github.com/PO-31/QtReports/wiki/tag_band)
* [CDATA](https://github.com/PO-31/QtReports/wiki/tag_CDATA)
* [crosstab](https://github.com/PO-31/QtReports/wiki/tag_crosstab)
* [detail](https://github.com/PO-31/QtReports/wiki/tag_Detail)
* [ellipse](https://github.com/PO-31/QtReports/wiki/tag_Ellipse)
* [field](https://github.com/PO-31/QtReports/wiki/tag_Field)
* [graphicElements](https://github.com/PO-31/QtReports/wiki/tag_GraphicElement)
* [group](https://github.com/PO-31/QtReports/wiki/tag_Group)
* [image](https://github.com/PO-31/QtReports/wiki/tag_Image)
* [line](https://github.com/PO-31/QtReports/wiki/tag_Line)
* [parameter](https://github.com/PO-31/QtReports/wiki/tag_Parameter)
* [queryString](https://github.com/PO-31/QtReports/wiki/tag_queryString)
* [rect](https://github.com/PO-31/QtReports/wiki/tag_Rect)
* [report](https://github.com/PO-31/QtReports/wiki/tag_Report)
* [reportElement](https://github.com/PO-31/QtReports/wiki/tag_ReportElement)
* [staticText](https://github.com/PO-31/QtReports/wiki/tag_StaticText)
* [style](https://github.com/PO-31/QtReports/wiki/tag_Style)
* [summary](https://github.com/PO-31/QtReports/wiki/tag_summary)
* [text](https://github.com/PO-31/QtReports/wiki/tag_Text)
* [textElement](https://github.com/PO-31/QtReports/wiki/tag_TextElement)
* [textField](https://github.com/PO-31/QtReports/wiki/tag_TextField)
* [textFieldExpression](https://github.com/PO-31/QtReports/wiki/tag_TextFieldExpression)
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
```xml
<report>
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
	    <textField>
	        <textElement >
	        <reportElement  />
	        <textFieldExpression class="">
                    <![CDATA[$F{}]]>
                </textFieldExpression>
	        </textElement>
            </textField>
        <band>
    </detail>
</report>
```
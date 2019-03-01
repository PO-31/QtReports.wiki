# Line

 Тег `line` - Определение линейного объекта (линия).

## Атрибуты
 -`direction`- (направление) Линии рисуются в виде диагоналей прямоугольника, определяемого свойствами элемента отчета. Этот атрибут указывает, какая из двух диагоналей должна быть нарисована.
## Класс, реализующий тег Line:
 class Line : public Widget {

        public:
            Line();
            ~Line();

        private:
  };

## Пример использования
 `<line>`

        <reportElement x="100" y="0" width="1" height="100" style="Arial_Normal" />

        <textElement textVAlignment="Bottom" textAlignment="Left">

            <font isBold="true"/>

        </textElement>
 
 `</line>`
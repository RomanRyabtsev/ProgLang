# Языки программирования
## Лабораторная работа 12

**Первые шесть заданий требуется выполнить на языке С++.**
### Задание 1 **(2)**

*Запишите класс* **box** *с тремя скрытыми полями типа с плавающей
точкой:* **length**, **widht**, **height**. *Добавьте в класс инициализирующий
конструктор. Найдите размер одного объекта этого класса с
использованием* **sizeof**.
<img width="2186" height="741" alt="image" src="https://github.com/user-attachments/assets/107b7cc7-4ab4-4a74-bc3d-0d3ee3c362dd" />
Результат: 24 байта (так как каждое из трёх полей типа double занимает 8 байт; при использовании float размер составит 12 байт).

### Задание 2 **(2)**

*Добавьте в класс методы для вычисления объема коробки и
площади поверхности всех граней. Напишите программу, тестирующую
работу методов. Проверьте, изменился ли размер одного объекта этого
класса. Объясните результат*
<img width="2059" height="737" alt="image" src="https://github.com/user-attachments/assets/492879f4-3e80-4a54-9fff-4761f89e6edd" />
Объяснение результата: Размер объекта не изменился (остался 24 байта), так как обычные методы класса хранятся в памяти отдельно в единственном экземпляре и не занимают место внутри каждого объекта.


### Задание 3 **(2)**

*Создайте два объекта* **x** *и* **y** *класса* **box** *в куче. Напишите
программу, для проверки работы методов, которая будет использовать
оба объекта. Не забывайте, что объекты созданные в куче следует
освобождать.*
<img width="2179" height="744" alt="image" src="https://github.com/user-attachments/assets/79f32b9a-d70d-4806-8cff-a353f2d44273" />




### Задание 4 **(2)**

*Добавьте в класс одно статическое поле и метод для вывода
адресов всех четырех полей. Создайте три объекта этого класса в
куче, в статической памяти и на стеке. Выведите адреса полей.
Объясните результат.*
<img width="2156" height="759" alt="image" src="https://github.com/user-attachments/assets/df8e892c-1a5b-43da-bd8c-3472f485ae33" />

Адрес статического поля count одинаковый для всех объектов, так как оно хранится в единственном экземпляре в статической памяти. Обычные поля у каждого объекта имеют свои адреса (в сегменте данных, на стеке или в куче), и внутри объекта идут подряд с шагом 8 байт.


   

### Задание 5 **(2)**

*Напишите программу, которая продемонстрирует разницу между
присваиванием* ```x=y``` *и* ```*x=*y```.
<img width="779" height="630" alt="image" src="https://github.com/user-attachments/assets/738d25f8-a715-4582-bb9e-ce01f2051c3a" />
*x = *y копирует только значения полей, объекты остаются по разным адресам и не зависят друг от друга. x = y копирует сам адрес, после чего оба указателя ссылаются на один и тот же объект в памяти.



### Задание 6 **(3)**

*Запишите класс* **rational** *(рациональное число, представленное в
виде дроби).*
```
class rational {
private :
    long long nom;
    unsigned long long denom;
};
```
*Добавьте в класс конструкторы так, чтобы:*

* *по умолчанию дробь инициализировалась как* ```0/1```;
* *работала инициализация* ```rational r = 3;```
* *работала инициализация* ```rational r(-2, 3);```
* *работала инициализация* ```rational t = r;```
  <img width="890" height="694" alt="image" src="https://github.com/user-attachments/assets/ac374feb-5014-475a-a440-f91478056087" />


### Задание 7 **(2)**

*Напишите программу на Python в которой будет определяться
класс* **Point** *с двумя полями* **x** *и* **y**. *Класс должен содержать
конструктор и метод* **__str__** *для создания текстового представления
точки.*
<img width="530" height="320" alt="image" src="https://github.com/user-attachments/assets/9818cba1-0b6a-4a05-aed5-b0ee3d7633d1" />


*Напишите программу для проверки работы методов.*

### Задание 8 **(2)**

*Напишите программу на Python в которой будет определяться класс*
**Rectangle** *с двумя полями типа* **Point**. *Точки задают левый верхний
и правый нижний угол прямоугольника. Класс должен содержать
конструктор и метод* **__str__** *для создания текстового представления
прямоугольника.* 

*Напишите программу для проверки работы методов.*
<img width="2157" height="761" alt="image" src="https://github.com/user-attachments/assets/fe7349df-43b2-4188-960f-089c48262363" />
``` 
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __str__(self):
        return f"Point({self.x}, {self.y})"


class Rectangle:
    def __init__(self, top_left, bottom_right):
        self.top_left = top_left
        self.bottom_right = bottom_right

    def __str__(self):
        return f"Rectangle({self.top_left}, {self.bottom_right})"


p1 = Point(1, 5)
p2 = Point(6, 2)
rect = Rectangle(p1, p2)

print(rect)

```


### Задание 9 **(2)**

*Добавьте в класс функцию для вычисления площади
прямоугольника. Функцию следует добавить не в момент
определения класса, а в процессе работы программы.*

*Проверьте работоспособность функции.*
<img width="2062" height="758" alt="image" src="https://github.com/user-attachments/assets/765a5a76-5349-4a34-84af-9ff4f5263c54" />
```
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __str__(self):
        return f"Point({self.x}, {self.y})"


class Rectangle:
    def __init__(self, top_left, bottom_right):
        self.top_left = top_left
        self.bottom_right = bottom_right

    def __str__(self):
        return f"Rectangle({self.top_left}, {self.bottom_right})"


def calc_area(self):
    width = abs(self.bottom_right.x - self.top_left.x)
    height = abs(self.top_left.y - self.bottom_right.y)
    return width * height


Rectangle.area = calc_area

rect = Rectangle(Point(1, 5), Point(6, 2))
print(rect)
print("Площадь:", rect.area())
```



### Задание 10 **(2)**

*Добавьте в программу класс* **Segment** *с двумя полями типа*
**Point**. *Точки задают концы отрезка. Класс должен содержать
конструктор, метод* **__str__** *для создания текстового представления
отрезка и метод* **length** *для нахождения длины отрезка.*

*Напишите программу для проверки работы методов.*

*Измените тип ранее созданного объекта класса* **Rectangle** *на* **Segment**.
*Объект должен создаваться с типом* **Rectangle**, *а после изменить тип
на* **Segment**.

*Проверьте работу методов до и после изменения типа.*
import math

```
class Point:
    def __init__(self, x, y):
        self.x = x
        self.y = y

    def __str__(self):
        return f"Point({self.x}, {self.y})"


class Rectangle:
    def __init__(self, p1, p2):
        self.p1 = p1
        self.p2 = p2

    def __str__(self):
        return f"Rectangle({self.p1}, {self.p2})"

    def area(self):
        return abs(self.p2.x - self.p1.x) * abs(self.p1.y - self.p2.y)


class Segment:
    def __init__(self, p1, p2):
        self.p1 = p1
        self.p2 = p2

    def __str__(self):
        return f"Segment({self.p1}, {self.p2})"

    def length(self):
        return math.hypot(self.p2.x - self.p1.x, self.p2.y - self.p1.y)


seg = Segment(Point(0, 0), Point(3, 4))
print(seg)
print("Длина:", seg.length())

obj = Rectangle(Point(1, 5), Point(4, 1))
print(obj)
print("Площадь до смены типа:", obj.area())

obj.__class__ = Segment
print(obj)
print("Длина после смены типа:", obj.length())
```

<img width="2190" height="749" alt="image" src="https://github.com/user-attachments/assets/dc2a6516-570c-4084-8217-cf924ff06e6b" />

## Дополнительные задания

### Задание 1 **(20)**

*Напишите на языке С++ класс* **matrix** для работы с матрицами квадратного вида. Напишите методы для нахождения 
определителя матрицы, для сложения и умножения матриц, для умножения матрицы на число.


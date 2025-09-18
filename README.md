# homework_5

Завдання 1: Перевірка типів і атрибутів об'єктів

Напишіть функцію analyze_object(obj), яка приймає будь-який об'єкт та виводить: 

Тип об'єкта.
Список всіх методів та атрибутів об'єкта.
Тип кожного атрибута.
Приклад виконання:

Copy code
class MyClass:
    def __init__(self, value):
        self.value = value
 
    def say_hello(self):
        return f"Hello, {self.value}"
 

obj = MyClass("World")
analyze_object(obj)
Очікуваний результат:

Тип об'єкта: <class '__main__.MyClass'>

Атрибути і методи:

- value: <class 'str'>

- say_hello: <class 'method'>

Завдання 2: Динамічний виклик функцій

Реалізуйте функцію call_function(obj, method_name, *args), яка приймає об'єкт, назву методу в вигляді рядка та довільні аргументи для цього методу. Функція повинна викликати відповідний метод об'єкта і повернути результат.

Приклад виконання:

Copy code
class Calculator:
    def add(self, a, b):
        return a + b
 
    def subtract(self, a, b):
        return a - b
 

calc = Calculator()
print(call_function(calc, "add", 10, 5))  # 15
print(call_function(calc, "subtract", 10, 5))  # 5
Очікуваний результат:

15

5

Завдання 3: Інспекція модулів

Напишіть програму, яка приймає на вхід назву модуля (рядок) та виводить список усіх класів, функцій та їхніх сигнатур у модулі. Використовуйте модуль inspect.

Приклад виконання:

Copy code
analyze_module("math")
Очікуваний результат:

Функції:

- acos(x)

- asin(x)

- atan(x, y)

...

Класи:

- <немає класів у модулі math>

Завдання 4: Створення класу динамічно

Напишіть функцію create_class(class_name, methods), яка створює клас з заданим іменем та методами.

Методи передаються у вигляді словника, де ключі — це назви методів, а значення

— функції.

Приклад виконання:

Copy code
def say_hello(self):
    return "Hello!"
 

def say_goodbye(self):
    return "Goodbye!"
 

methods = {
    "say_hello": say_hello,
    "say_goodbye": say_goodbye
}
 
MyDynamicClass = create_class("MyDynamicClass", methods)
 
obj = MyDynamicClass()
print(obj.say_hello())  # Hello!
print(obj.say_goodbye())  # Goodbye!
Очікуваний результат:

Hello!

Goodbye!

Завдання 5: Модифікація атрибутів під час виконання

Напишіть клас MutableClass, який має методи для динамічного додавання та видалення атрибутів об'єкта. Реалізуйте методи add_attribute(name, value) та remove_attribute(name).

Приклад виконання:

Copy code
obj = MutableClass()
 
obj.add_attribute("name", "Python")
print(obj.name)  # Python
 
obj.remove_attribute("name")
# print(obj.name)  # Виникне помилка, атрибут видалений
Очікуваний результат:

Python

Завдання 6: Інтерсепція методів класу (Proxy)

Напишіть клас Proxy, який приймає на вхід об'єкт і переадресовує виклики методів цього об'єкта, додатково логуючи виклики (наприклад, виводячи назву методу та аргументи).

Приклад виконання:

Copy code
class MyClass:
    def greet(self, name):
        return f"Hello, {name}!"

 
obj = MyClass()
proxy = Proxy(obj)

print(proxy.greet("Alice"))
Очікуваний результат:

Calling method:

greet with args: ('Alice',)

Hello, Alice!

Завдання 7: Декоратор для логування викликів методів

Реалізуйте декоратор log_methods, який додається до класу і логуватиме виклики всіх його методів (назва методу та аргументи).

Приклад виконання:

Copy code
@log_methods
class MyClass:
    def add(self, a, b):
        return a + b
 
    def subtract(self, a, b):
        return a - b
 

obj = MyClass()
obj.add(5, 3)      # Logging: add called with (5, 3)
obj.subtract(5, 3) # Logging: subtract called with (5, 3)
Очікуваний результат:

Logging: add called with (5, 3)

Logging: subtract called with (5, 3)

Завдання 8: Перевірка успадкування та методів класу

Напишіть функцію analyze_inheritance(cls), яка приймає клас, аналізує його спадкування та виводить усі методи, які він наслідує від базових класів.

Приклад виконання:

Copy code
class Parent:
    def parent_method(self):
        pass
 

class Child(Parent):
    def child_method(self):
        pass
 

analyze_inheritance(Child)
Очікуваний результат:

Клас Child наслідує:

- parent_method з Parent

Завдання 9: Динамічне додавання властивостей

Напишіть клас DynamicProperties, в якому можна динамічно додавати властивості через методи. Використовуйте вбудовані

функції property() для створення геттера та сеттера під час виконання програми.

Приклад виконання:

Copy code
obj = DynamicProperties()
obj.add_property('name', 'default_name')
print(obj.name)  # default_name
obj.name = "Python"
print(obj.name)  # Python
Очікуваний результат:

default_name

Python

Завдання 10: Метаклас для контролю створення класів

Реалізуйте метаклас SingletonMeta, який гарантує, що клас може мати лише один екземпляр (патерн Singleton). Якщо екземпляр класу вже створений, наступні виклики повинні повертати той самий об'єкт.

Приклад виконання:

Copy code
class Singleton(metaclass=SingletonMeta):
    def __init__(self):
        print("Creating instance")
 

obj1 = Singleton()  # Creating instance
obj2 = Singleton()   
print(obj1 is obj2)  # True
Очікуваний результат:

Creating instance

True

Завдання 11: Метаклас для обмеження кількості атрибутів (опціонально)

Реалізуйте метаклас LimitedAttributesMeta, який дозволяє класам мати лише фіксовану кількість атрибутів (наприклад, максимум 3). Якщо додати більше атрибутів, має виникати помилка.

Приклад виконання:

Copy code
class LimitedClass(metaclass=LimitedAttributesMeta):
    attr1 = 1
    attr2 = 2
    attr3 = 3
    # attr4 = 4  # Викличе помилку
 

obj = LimitedClass()
Очікуваний результат:

TypeError: Клас LimitedClass не може мати більше 3 атрибутів.

Завдання 12: Автоматичне логування доступу до атрибутів (опціонально)

Створіть метаклас LoggingMeta, який автоматично додає логування при доступі до будь-якого атрибута класу. Кожен раз, коли атрибут змінюється або читається, повинно з'являтися повідомлення в консолі.

Приклад виконання:

Copy code
class MyClass(metaclass=LoggingMeta):
    def __init__(self, name):
        self.name = name
 

obj = MyClass("Python")
print(obj.name)  # Logging: accessed 'name'
obj.name = "New Python"  # Logging: modified 'name'
Очікуваний результат:

Logging: accessed 'name'

Logging: modified 'name'

Завдання 13: Автоматична генерація методів для полів класу (опціонально)

Реалізуйте метаклас AutoMethodMeta, який автоматично генерує методи геттера та сеттера для кожного атрибута класу. Метод повинен починатися з get_<attribute>() та set_<attribute>(value).

Приклад виконання:

Copy code
class Person(metaclass=AutoMethodMeta):
    name = "John"
    age = 30
 

p = Person()
print(p.get_name())  # John
p.set_age(31)
print(p.get_age())  # 31
Очікуваний результат:

John

31

Завдання 14: Метаклас для перевірки типів полів (опціонально)

Задача: Реалізуйте метаклас TypeCheckedMeta, який перевіряє типи атрибутів при їх встановленні. Якщо тип значення не відповідає типовому опису, має виникати помилка.

Приклад виконання:

Copy code
class Person(metaclass=TypeCheckedMeta):
    name: str = ""
    age: int = 0

 
p = Person()
p.name = "John"  # Все добре
p.age = "30"     # Викличе помилку, очікується int
Очікуваний результат:

TypeError: Для атрибута 'age' очікується тип 'int', але отримано 'str'.

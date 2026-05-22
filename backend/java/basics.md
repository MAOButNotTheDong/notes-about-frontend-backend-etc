# Основы Java (HashCode, обёртки, авто-боксинг, методы, Scanner, Generics)

## Содержание

- [HashCode()](#hashcode)
- [Wrapper classes, Autoboxing and Unboxing](#wrapper-classes-autoboxing-and-unboxing)
- [Происходит ли авто анбоксинг и боксинг, когда тип расширяется например int -> Long, Integer -> long?](#происходит-ли-авто-анбоксинг-и-боксинг-когда-тип-расширяется-например-int---long-integer---long)
- [Метод / Method](#метод--method)
- [Класс Scanner](#класс-scanner)
- [Generics.](#generics)

### HashCode()

- Перед вызовом `Objects.hash(model, year);` , если хотя бы одна переменная имеет приметивный тип, то она оборачивается в класс Обертку и передается в метод `hash();`
    - Code
        
        ```java
        @Override
            public int hashCode() {
        //      int hash1 = 31 * model.hashCode() + year
        /*Вызовется метод у Integer.java
        @IntrinsicCandidate
            public static Integer valueOf(int i) {
                if (i >= IntegerCache.low && i <= IntegerCache.high)
                    return IntegerCache.cache[i + (-IntegerCache.low)];
                return new Integer(i);
            }
        */
                return Objects.hash(model, year); // int year; String model;
            }
        ```
        
- Если один из передаваемых переменных в методе `Objects.hash(model, year, models);` будет массив, то массив надо обернуть в `Arrays.*hashCode*(массив)` , а то для массива будет вызвана `Object.hashcode()` (вернет в результате хэш-код ссылки, то есть значение адреса). `hashcode()` и `equalds()` НЕ переопределены для массивов. Intellij IDEA подсказывает о наличии ошибки.
    - Картинка с примером, как неправильно
        
        ![hashcode-array-mistake](../assets/hashcode-array-mistake.png)
        
    - Код как правильно
        
        ```java
        @Override
            public int hashCode() {
        //      int hash1 = 31 * model.hashCode() + year
                String[] models = {"asdf", "sadfasfq", "sadfasa"};
                return Objects.hash(model, year, **Arrays.hashCode(models))**; // )Objects.hash(model, year, **models ошибка!**) 
            }
        ```
        
    

### Wrapper classes, Autoboxing and Unboxing

- Материалы на JavaRush
    
    [Типы-обертки детально](https://javarush.com/quests/lectures/questsyntaxpro.level12.lecture01)
    
    [Обёртки, распаковка и запаковка](https://javarush.com/groups/posts/1948-objertki-raspakovka-i-zapakovka)
    
- Материалы по Autoboxing and Unboxing
    
    "Кэшируемые значения (
    
    [из комментария на javarush](https://javarush.com/forum/382)
    
    )
    ————————————————
    boolean ->                      true...false
    byte,short, int, long ->    -128...127
    char->	                        0...127
    float, double ->                none
    ————————————————
    
    [Stackoverflow. autoboxing](https://stackoverflow.com/questions/3130311/weird-integer-boxing-in-java)
    
    [5.1.7. Boxing Conversion](https://docs.oracle.com/javase/specs/jls/se7/html/jls-5.html#jls-5.1.7)
    

### Происходит ли авто анбоксинг и боксинг, когда тип расширяется например int -> Long, Integer -> long?

- **Boxing** — превращение примитива в обёртку: `int → Integer`.
- **Unboxing** — превращение обёртки в примитив: `Integer → int`.

```java
int x = 10;
Long y = x; // ?
❌ Это ошибка компиляции.
Чтобы работало:
Long y = (long) x;     // явное приведение к long
Long z = Long.valueOf(x); // боксинг

Integer a = 10;
long b = a; // ?
✅ Работает.
```

- **Авто-анбоксинг работает только в "родной" примитив** (`Integer → int`, `Long → long`).
- После анбоксинга возможны **обычные преобразования примитивов** (например, `int → long`).
- **Автобоксинг работает только в "свою" обёртку** (`int → Integer`, `long → Long`).
    
    Прямого `int → Long` или `Integer → Long` нет — только через промежуточное преобразование.
    

### Метод / Method

- Что такое сигнатура метода? 
Имя метода и типы его параметров называются **сигнатурой метода**. Пример: `sum(int, int)`
Каждый класс должен иметь не методы с уникальными именами, а методы с уникальными сигнатурами.
- Отличие аргументов метода от параметров метода?
Параметры метода — это именно переменные ( `public static void printLines(String text, int count)` - метод `printLines` с параметрами `String text`, `int count`), которым присваиваются определенные значения при вызове метода. 
Сами же значения `"Привет"`, `"Пока"`, `10` и `20` называются аргументами метода.

### Класс Scanner

- Методы `nextInt(), nextDouble()` и т.д оставляют экранирующие последовательности (escape sequence) в потоке ввода и если дальше будут стоять `nextLine()`, то он вернет его как следующую строку

### Generics.

- As per [Java Documentation](https://docs.oracle.com/javase/tutorial/java/generics/restrictions.html#instantiate), generic type variables can only be instantiated with reference types, not primitive types.
So, anything that is used as generics has to be convertable to Object (in this example get(0) returns an Object ), and the primitive types aren't. So **they can't be used in generics.** [Source link](https://stackoverflow.com/questions/2721546/why-dont-java-generics-support-primitive-types)

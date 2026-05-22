# Patterns

## Содержание

- [Observer. Наблюдатель](#observer-наблюдатель)
- [Decorator](#decorator)
- [Фабрика (Factory)](#фабрика-factory)
- [Команда (Command Pattern)](#команда-command-pattern)
- [Адаптер (Adapter)](#адаптер-adapter)
- [Фасад (Facade)](#фасад-facade)
- [Шаблонный метод (Template Method)](#шаблонный-метод-template-method)
- [Компановщик (Compsite)](#компановщик-compsite)
- [Состояние (State)](#состояние-state)

### Observer. Наблюдатель

In this example, the **Observer** pattern lets the text editor object notify other service objects about changes in its state.

![observer-pattern](../assets/observer-pattern.png)

- **Subject (Издатель)**
    - Имеет методы:
        - `registerObserver(Observer o)`
        - `removeObserver(Observer o)`
        - `notifyObservers()`
- **Observer (Наблюдатель)**
    - Интерфейс с методом:
        - `update(...)` — вызывается, когда у Subject происходят изменения.
- **ConcreteSubject (Конкретный издатель)**
    - Реализует интерфейс Subject, хранит список наблюдателей и уведомляет их при изменении состояния.
- **ConcreteObserver (Конкретный наблюдатель)**
    - Реализует интерфейс Observer и обновляет себя на основе данных от Subject.

### Decorator

![decorator-pattern](../assets/decorator-pattern.png)

Каждый декоратор:

- реализует тот же интерфейс, что и оригинальный объект,
- **принимает объект этого же интерфейса** (wrappee) в конструкторе,
- **делегирует** ему вызовы, дополняя результат (до или после вызова).

### Фабрика (Factory)

Паттерн "Фабрика" в Java относится к категории **порождающих шаблонов проектирования**, и существует в двух основных вариантах:

1. **Простая фабрика (Simple Factory)** — неофициальный паттерн, реализующий логику создания объектов в одном методе.

```java
class ShapeFactory {
    public Shape createShape(String type) {
        if (type.equalsIgnoreCase("circle")) {
            return new Circle();
        } else if (type.equalsIgnoreCase("square")) {
            return new Square();
        }
        return null;
    }
}
```

1. **Фабричный метод (Factory Method)** — официальный паттерн из книги "Design Patterns" (GoF).

```java
interface Product {
    void use();
}

class ConcreteProductA implements Product {
    public void use() {
        System.out.println("Using Product A");
    }
}

abstract class Creator {
    public abstract Product factoryMethod();
}

class ConcreteCreatorA extends Creator {
    public Product factoryMethod() {
        return new ConcreteProductA();
    }
}
```

1. **Абстрактная фабрика (Abstract Factory)** — ещё один порождающий паттерн, позволяющий создавать семейства взаимосвязанных объектов.

```java
interface GUIFactory {
    Button createButton();
    Checkbox createCheckbox();
}

class WindowsFactory implements GUIFactory {
    public Button createButton() {
        return new WindowsButton();
    }
    public Checkbox createCheckbox() {
        return new WindowsCheckbox();
    }
}

GUIFactory factory = new WindowsFactory();
Button button = factory.createButton();
button.paint();

```

### Команда (Command Pattern)

Паттерн "Команда" (Command Pattern) в Java используется для инкапсуляции запроса в объект, что позволяет параметризовать объекты с операциями, откладывать выполнение или поддерживать отмену операций. Это особенно полезно, когда нужно передавать действия как параметры, реализовать очереди задач или операции отмены.

- Создаём объекты получателей.
- Создаём объекты команд, связав их с получателями.
- Создаём объекты отправителей, связав их с командами.

Структура паттерна "Команда"

Компоненты:

1. **Command (Интерфейс команды)** — определяет метод `execute()`.
2. **ConcreteCommand (Конкретная команда)** — реализует `Command`, вызывает методы на получателе.
3. **Receiver (Получатель)** — объект, выполняющий действие.
4. **Invoker (Инициатор)** — объект, который вызывает команду.
5. **Client (Клиент)** — создает конкретную команду и задаёт получателя.
- пример
    
    ```java
    // Command
    interface Command {
        void execute();
    }
    
    // Receiver
    class Light {
        void turnOn() {
            System.out.println("Light is ON");
        }
    
        void turnOff() {
            System.out.println("Light is OFF");
        }
    }
    
    // ConcreteCommand
    class TurnOnLightCommand implements Command {
        private Light light;
    
        public TurnOnLightCommand(Light light) {
            this.light = light;
        }
    
        public void execute() {
            light.turnOn();
        }
    }
    
    class TurnOffLightCommand implements Command {
        private Light light;
    
        public TurnOffLightCommand(Light light) {
            this.light = light;
        }
    
        public void execute() {
            light.turnOff();
        }
    }
    
    // Invoker
    class RemoteControl {
        private Command command;
    
        public void setCommand(Command command) {
            this.command = command;
        }
    
        public void pressButton() {
            command.execute();
        }
    }
    
    // Client
    public class CommandPatternExample {
        public static void main(String[] args) {
            Light light = new Light();
    
            Command lightOn = new TurnOnLightCommand(light);
            Command lightOff = new TurnOffLightCommand(light);
    
            RemoteControl remote = new RemoteControl();
    
            remote.setCommand(lightOn);
            remote.pressButton();
    
            remote.setCommand(lightOff);
            remote.pressButton();
        }
    }
    
    ```
    

✅ Преимущества

- Убирает прямую зависимость между объектами, вызывающими операции, и объектами, которые их непосредственно выполняют.
- Позволяет реализовать простую отмену и повтор операций.
- Позволяет реализовать отложенный запуск операций.
- Позволяет собирать сложные команды из простых.
- Реализует *принцип открытости/закрытости*.

❌Недостатки

 Усложняет код программы из-за введения множества дополнительных классов.

### **Адаптер** (Adapter)

Паттерн **Адаптер** (Adapter) — это структурный шаблон проектирования, который позволяет объектам с несовместимыми интерфейсами работать вместе. Он оборачивает один интерфейс в другой, ожидаемый клиентом.

Существует **два типа адаптеров**:

1. **Адаптер объектов (Object Adapter)** — использует **композицию**.
2. **Адаптер классов (Class Adapter)** — использует **наследование** (возможен только в языках с одиночным наследованием от классов, как Java).

| Характеристика | Адаптер объекта | Адаптер класса |
| --- | --- | --- |
| Основан на | Композиции | Наследовании |
| Гибкость | Высокая (можно адаптировать несколько классов) | Низкая (жесткая связь) |
| Наследование | Не требуется | Требуется |
| Расширяемость | Легче расширяется | Менее гибкий |

 Шаги для реализации паттерна Адаптер:

Шаг 1: Определи целевой интерфейс (то, с чем работает клиент)

```java
interface Target {
    void request();
}
```

 Шаг 2: Определи несовместимый (существующий) класс

```java
class Adaptee {
    void specificRequest() {
        System.out.println("Adaptee: specificRequest");
    }
}
```

Шаг 3: Создай адаптер (реализует целевой интерфейс и использует адаптируемый класс)

```java
class Adapter implements Target {
    private Adaptee adaptee;

    public Adapter(Adaptee adaptee) {
        this.adaptee = adaptee;
    }

    @Override
    public void request() {
        adaptee.specificRequest(); // Делегирует вызов
    }
}
```

Шаг 4: Используй адаптер в клиентском коде

```java
public class Main {
    public static void main(String[] args) {
        Adaptee oldObject = new Adaptee();
        Target adapted = new Adapter(oldObject);

        adapted.request(); // Работает, даже если Adaptee несовместим напрямую
    }
}
```

### **Фасад (Facade)**

Паттерн **Фасад (Facade)** в Java используется для упрощения взаимодействия с подсистемой, состоящей из множества классов. Он предоставляет один унифицированный интерфейс вместо множества интерфейсов в подсистеме.

1. **Подсистемы**

```java
class DVDPlayer {
    public void on() {
        System.out.println("DVD Player включён");
    }
    public void play(String movie) {
        System.out.println("Воспроизведение фильма: " + movie);
    }
    public void off() {
        System.out.println("DVD Player выключен");
    }
}

class Projector {
    public void on() {
        System.out.println("Проектор включён");
    }
    public void off() {
        System.out.println("Проектор выключен");
    }
}

class SoundSystem {
    public void on() {
        System.out.println("Аудиосистема включена");
    }
    public void setVolume(int level) {
        System.out.println("Громкость установлена на " + level);
    }
    public void off() {
        System.out.println("Аудиосистема выключена");
    }
}

```

1.  **Фасад**

```java
class HomeTheaterFacade {
    private DVDPlayer dvd;
    private Projector projector;
    private SoundSystem sound;

    public HomeTheaterFacade(DVDPlayer dvd, Projector projector, SoundSystem sound) {
        this.dvd = dvd;
        this.projector = projector;
        this.sound = sound;
    }

    public void watchMovie(String movie) {
        System.out.println("Приготовление к просмотру фильма...");
        projector.on();
        sound.on();
        sound.setVolume(5);
        dvd.on();
        dvd.play(movie);
    }

    public void endMovie() {
        System.out.println("Завершение сеанса...");
        dvd.off();
        sound.off();
        projector.off();
    }
}
```

3. **Использование**

```java
public class Main {
    public static void main(String[] args) {
        DVDPlayer dvd = new DVDPlayer();
        Projector projector = new Projector();
        SoundSystem sound = new SoundSystem();

        HomeTheaterFacade homeTheater = new HomeTheaterFacade(dvd, projector, sound);

        homeTheater.watchMovie("Интерстеллар");
        homeTheater.endMovie();
    }
}
```

✅ Преимущества фасада:

- Снижает связанность между клиентом и подсистемой.
- Упрощает использование сложных библиотек или систем.
- Складывает логику инициализации и завершения в одном месте.

### **Шаблонный метод (Template Method)**

**Шаблонный метод (Template Method)** — это поведенческий паттерн проектирования, который определяет **общий алгоритм** выполнения задачи в **суперклассе**, позволяя подклассам **переопределять отдельные шаги** алгоритма без изменения его структуры.

1. Абстрактный класс с шаблонным методом

```java
abstract class Beverage {
    // Шаблонный метод — final, чтобы запретить переопределение
    public final void prepareRecipe() {
        boilWater();
        brew();
        pourInCup();
        addCondiments();
    }

    void boilWater() {
        System.out.println("Кипятим воду");
    }

    void pourInCup() {
        System.out.println("Наливаем в чашку");
    }

    // Абстрактные шаги — реализуются подклассами
    abstract void brew();
    abstract void addCondiments();
}

```

2. Конкретные классы

```java
class Tea extends Beverage {
    void brew() {
        System.out.println("Завариваем чай");
    }

    void addCondiments() {
        System.out.println("Добавляем лимон");
    }
}

class Coffee extends Beverage {
    void brew() {
        System.out.println("Завариваем кофе");
    }

    void addCondiments() {
        System.out.println("Добавляем сахар и молоко");
    }
}

```

3. Использование

```java
public class Main {
    public static void main(String[] args) {
        Beverage tea = new Tea();
        tea.prepareRecipe();

        System.out.println();

        Beverage coffee = new Coffee();
        coffee.prepareRecipe();
    }
}

```

Преимущества:

- Повторно используется структура алгоритма.
- Инкапсулирует различия в подклассах.
- Соблюдает принцип инверсии управления.

### Компановщик (Compsite)

Структура паттерна Компоновщик

1. **Component** — общий интерфейс для всех объектов в структуре.
2. **Leaf** — отдельный (простой) объект, не содержащий вложенных компонентов.
3. **Composite** — объект, содержащий другие компоненты (в том числе и другие Composite
- Пример 1
    
    ```java
    import java.util.ArrayList;
    import java.util.List;
    
    // Component
    interface Graphic {
        void draw();
    }
    
    // Leaf
    class Circle implements Graphic {
        public void draw() {
            System.out.println("Drawing a Circle");
        }
    }
    
    // Leaf
    class Square implements Graphic {
        public void draw() {
            System.out.println("Drawing a Square");
        }
    }
    
    // Composite
    class CompositeGraphic implements Graphic {
        private List<Graphic> children = new ArrayList<>();
    
        public void add(Graphic graphic) {
            children.add(graphic);
        }
    
        public void remove(Graphic graphic) {
            children.remove(graphic);
        }
    
        public void draw() {
            for (Graphic g : children) {
                g.draw();
            }
        }
    }
    
    // Клиентский код
    public class Main {
        public static void main(String[] args) {
            Graphic circle1 = new Circle();
            Graphic circle2 = new Circle();
            Graphic square = new Square();
    
            CompositeGraphic composite1 = new CompositeGraphic();
            composite1.add(circle1);
            composite1.add(square);
    
            CompositeGraphic composite2 = new CompositeGraphic();
            composite2.add(circle2);
            composite2.add(composite1);
    
            composite2.draw();
        }
    }
    
    ```
    
- Пример 2
    
    ```java
    import java.util.ArrayList;
    import java.util.List;
    
    // Общий компонент
    interface FileSystemItem {
        void print(String indent);
    }
    
    // Лист — файл
    class File implements FileSystemItem {
        private String name;
    
        public File(String name) {
            this.name = name;
        }
    
        @Override
        public void print(String indent) {
            System.out.println(indent + "- File: " + name);
        }
    }
    
    // Компоновщик — директория
    class Directory implements FileSystemItem {
        private String name;
        private List<FileSystemItem> children = new ArrayList<>();
    
        public Directory(String name) {
            this.name = name;
        }
    
        public void add(FileSystemItem item) {
            children.add(item);
        }
    
        public void remove(FileSystemItem item) {
            children.remove(item);
        }
    
        @Override
        public void print(String indent) {
            System.out.println(indent + "+ Directory: " + name);
            for (FileSystemItem item : children) {
                item.print(indent + "  ");
            }
        }
    }
    
    // Клиентский код
    public class Main {
        public static void main(String[] args) {
            FileSystemItem file1 = new File("readme.txt");
            FileSystemItem file2 = new File("photo.jpg");
    
            Directory documents = new Directory("Documents");
            documents.add(file1);
    
            Directory pictures = new Directory("Pictures");
            pictures.add(file2);
    
            Directory home = new Directory("Home");
            home.add(documents);
            home.add(pictures);
    
            home.print("");
        }
    }
    
    ```
    

### Состояние (State)

Паттерн **Состояние (State)** — это поведенческий паттерн проектирования, который позволяет объекту изменять своё поведение в зависимости от своего внутреннего состояния. При этом создаётся впечатление, что изменился класс объекта.

**Когда применять паттерн Состояние**

- Поведение объекта зависит от его состояния, и требуется менять это поведение во время выполнения.
- В коде присутствуют многочисленные операторы `if` или `switch`, которые выбирают поведение в зависимости от значения поля (например, `state`).
- Вы хотите избежать нагромождения условий и инкапсулировать конкретное поведение в отдельные классы.

```java
public interface State {
    void pressPlay(PlayerContext context);
}

public class PlayingState implements State {
    @Override
    public void pressPlay(PlayerContext context) {
        System.out.println("Пауза воспроизведения...");
        context.setState(new PausedState());
    }
}

public class PausedState implements State {
    @Override
    public void pressPlay(PlayerContext context) {
        System.out.println("Возобновление воспроизведения...");
        context.setState(new PlayingState());
    }
}

public class PlayerContext {
    private State state;

    public PlayerContext() {
        // Начальное состояние
        this.state = new PausedState();
    }

    public void setState(State state) {
        this.state = state;
    }

    public void pressPlay() {
        state.pressPlay(this);
    }
}

```

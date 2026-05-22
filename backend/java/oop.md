# ООП

## Содержание

- [ООП — основные принципы](#ооп--основные-принципы)
- [Functional interfaces](#functional-interfaces)
- [Lambda](#lambda)
- [Какие виды ссылок на методы вы знаете?](#какие-виды-ссылок-на-методы-вы-знаете)
- [Особенности замыканий в Java:](#особенности-замыканий-в-java)
- [Можно ли обращаться к дефолт методам функционального интерфейся из лямбды](#можно-ли-обращаться-к-дефолт-методам-функционального-интерфейся-из-лямбды)
- [Внутренний класс и вложенный класс](#внутренний-класс-и-вложенный-класс)
- [AtomicInteger](#atomicinteger)
- [Какие модификаторы доступа есть в Java? Какие применимы к классам?](#какие-модификаторы-доступа-есть-в-java-какие-применимы-к-классам)
- [К каким конструкциям Java применим модификатор static?](#к-каким-конструкциям-java-применим-модификатор-static)
- [Виды ссылок](#виды-ссылок)
- [Cleaner](#cleaner)
- [Сборщик мусора (garbage collector)](#сборщик-мусора-garbage-collector)
- [Уровни компиляции](#уровни-компиляции)
- [Статическое связывание (static binding)](#статическое-связывание-static-binding)
- [Динамическое связывание (dynamic binding)](#динамическое-связывание-dynamic-binding)
- [`Static import`](#static-import)
- [Затенение метода](#затенение-метода)
- [Как получить доступ к переопределенным методам родительского класса?](#как-получить-доступ-к-переопределенным-методам-родительского-класса)
- [Dynamic Proxy в Java](#dynamic-proxy-в-java)
- [класс String](#класс-string)
- [Что такое AOP?](#что-такое-aop)
- [IO and NIO (non-blocking IO)](#io-and-nio-non-blocking-io)
- [Stream API](#stream-api)
- [Date, Calendar, LocalDate, `SimpleDateFormat, DateTimeFormatter`](#date-calendar-localdate-simpledateformat-datetimeformatter)

- Может ли абстрактный класс иметь конструктор? да он имеет, он нужен для того, чтобы его наследики могли вызвать конструктор супер класса и прайват полям абстрактного класса устаовить какие-то значения.

### **ООП — основные принципы**

1. **Абстракция.**

Абстрагирование – это способ выделить набор общих характеристик объекта, исключая из рассмотрения частные и незначимые. Соответственно, абстракция – это набор всех таких характеристик.

1. **Инкапсуляция.** 

Это свойство системы, позволяющее объединить данные и методы, работающие с ними, в классе и скрыть детали реализации от пользователя, открыв только то, что необходимо при последующем использовании.

Цель инкапсуляции – уйти от зависимости внешнего интерфейса класса (то, что могут использовать другие классы) от реализации. Чтобы малейшее изменение в классе не влекло за собой изменение внешнего поведения класса)

1. Полиморфизм – это свойство системы использовать объекты с одинаковым интерфейсом без информации о типе и внутренней структуре объекта
2.  Наследование – это свойство системы, позволяющее описать новый класс на основе уже существующего с частично или полностью заимствующейся функциональностью

### Functional interfaces

- Сколько может быть методов в функциональном интерфейсе? В функциональном интерфейсе должен быть один абстрактный методи и может быть несколько дефольных методов.

Как вызывать default-метод интерфейса в реализующем этот интерфейс
классе?

Чтобы вызвать **`default`-метод интерфейса** в **классе**, реализующем этот интерфейс, используется специальный синтаксис:
`ИмяИнтерфейса.super.имяМетода();`

- пример
    
    ```java
    interface MyInterface {
        default void sayHello() {
            System.out.println("Hello from MyInterface");
        }
    }
    
    class MyClass implements MyInterface {
        @Override
        public void sayHello() {
            System.out.println("Hello from MyClass");
            
            // Вызов default-метода интерфейса
            MyInterface.super.sayHello();
        }
    }
    
    public class Main {
        public static void main(String[] args) {
            MyClass obj = new MyClass();
            obj.sayHello();
        }
    }
    
    ```
    
- Когда это нужно?
    
    

### Lambda

[https://slycreator.medium.com/deep-dive-into-lambda-expressions-in-java-c74c12910162](https://slycreator.medium.com/deep-dive-into-lambda-expressions-in-java-c74c12910162)

[How Java’s Lambda Expressions Work Under the Hood](https://medium.com/@AlexanderObregon/how-javas-lambda-expressions-work-under-the-hood-8f783ae37928)

📌 Что такое *Call Site*?

**Call Site** — это точка вызова метода, где JVM должна решить, **что именно вызывать**.

Для `invokedynamic` (динамического вызова), *Call Site* регистрируется и конфигурируется **в runtime**, а не во время компиляции.

📌 Что такое Bootstrap Method?
В Java, особенно в контексте `invokedynamic`, **bootstrap method** (или **bootstrap метод**) — это **специальный метод, который используется JVM для определения того, что именно нужно вызвать при динамическом вызове**.

Когда JVM впервые встречает инструкцию `invokedynamic`, она **не знает**, что конкретно вызвать. Вместо этого:

1. **Вызов `invokedynamic` указывает на bootstrap method**.
2. JVM вызывает этот bootstrap метод **один раз**.
3. Он возвращает объект `CallSite` (точку вызова), которая **определяет, что именно будет вызываться**.
4. После этого JVM использует этот `CallSite` для всех последующих вызовов `invokedynamic`.

Что значит "эффективно final"?

Переменная считается **эффективно final**, если после инициализации её значение не изменяется. То есть, даже если переменная не объявлена с ключевым словом `final`, компилятор требует, чтобы она в дальнейшем не менялась

Почему это важно?

1. **Безопасность и согласованность данны**
    
    Лямбда может выполняться асинхронно или после выхода из текущего метода, и если переменная могла бы измениться, то возникли бы проблемы с согласованностью данных.
    
2. **Иммутабельность контекста**
    
    Чтобы избежать ошибок при многопоточном выполнении, Java требует, чтобы переменная была неизменяемой — это делает поведение лямбды более предсказуемым.
    
3. **Особенности реализации**
    
    При компиляции лямбды значения локальных переменных копируются в скрытый объект. Если бы переменная могла изменяться, копия стала бы неактуальной.
    

Замыкание?

**Замыкание** (или **closure**) — это **функция, которая "захватывает" переменные из своей внешней области видимости**, даже после того, как эта область завершила выполнение.

В Java замыкания реализуются через **лямбда-выражения** или **вложенные классы**, и позволяют работать с переменными внешнего метода внутри лямбды.

### Какие виды ссылок на методы вы знаете?

Если существующий в классе метод уже делает все, что необходимо, то можно
воспользоваться механизмом method reference (ссылка на метод) для непосредственной
передачи этого метода. Такая ссылка передается в виде:

• на статический метод; `имя_класса::имя_статического_метода для статического метода;`
• на метод экземпляра; `объект_класса::имя_метода для метода экземпляра;`
• на конструктор. `название_класса::new для конструктора.`

### Особенности замыканий в Java:

- **Захватываются только "эффективно final" переменные** (неизменяемые).
- Компилятор **копирует значение переменной** внутрь сгенерированного класса лямбды.
- Это отличается, например, от JavaScript, где захватывается ссылка, а не значение.

### Можно ли обращаться к дефолт методам функционального интерфейся из лямбды

Краткий ответ: **нет**, напрямую вызвать `default`-метод из лямбда-выражения **нельзя**.

Потому что **лямбда-выражение — это не экземпляр интерфейса**, а просто **функциональная реализация абстрактного метода интерфейса**.

- В лямбде **нет ссылки на "this" интерфейса**, а значит, **нет доступа к его `default`методам**.
- JVM **генерирует скрытый класс**, реализующий **только один метод** (например, `run()` для `Runnable`), но **не добавляет туда другие методы интерфейса**.

### Внутренний класс и вложенный класс

- Вложенный (static) класс имеет только доступ к статическим полям и методам внешнего класса
- Внутренний класс имеет доступ ко все полям внешнего класса.
- Внутренний класс хранит ссылку на внешний класс
- Обращаться к ссылке внешнего класса можно по NameClass.this, а внутреннего по InnerNameClass.this
- Начиная с Java SE 16 во внутренних классах разрешено использовать статические члены, как и в случае со статическими вложенными классами. Эти изменения, как уже писал чуть ниже, были сделаны в рамках JEP 395, который добавил записи (Records) в язык Java. До Java SE 16 во внутренних классах можно было объявлять исключительно константы (поля помеченные модификаторами static и final).
- [Вложенные внутренние классы или Inner Class в Java](https://javarush.com/groups/posts/2181-vlozhennihe-vnutrennie-klassih)

- У локальных переменных нету начальных значений, даже для ссылочных типов.

### AtomicInteger

- в атомик интежере используется нативная команда, то есть команда CAS (compare-and-swap) реализованная в процессоре
- Например. `getAndAdd()`:в цикле вызывается и проверяется на выполнение эта команда (успешно или нет), если нет, то считывается новое значение волатильной переменной (значение их ячейки в памяти) и повторяется попытка.

### Какие модификаторы доступа есть в Java? Какие применимы к классам?

Класс может быть объявлен с модификатором **public** и **default**

- Какие модификаторы доступа есть в Java? Какие применимы к классам?
    
    private (приватный): члены класса доступны только внутри класса. Для обозначения
    используется служебное слово private.
    default, package-private, package level (доступ на уровне пакета): видимость класса/членов
    класса только внутри пакета. Является модификатором доступа по умолчанию –
    специальное обозначение не требуется.
    protected (защищенный): члены класса доступны внутри пакета и в наследниках. Для
    обозначения используется служебное слово protected.
    public (публичный): класс/члены класса доступны всем. Для обозначения используется
    служебное слово public.
    Последовательность модификаторов по возрастанию уровня закрытости: public, protected,
    default, private.
    Во время наследования возможно изменения модификаторов доступа в сторону большей
    видимости (для поддержания соответствия принципу подстановки Барбары Лисков).
    Класс может быть объявлен с модификатором public и default
    

**Вложенные (inner / nested) классы:**

- Можно использовать все модификаторы доступа:
    - `private` — виден только в внешнем классе
    - `protected` — виден в пакете и подклассах
    - package-private — виден только в пакете
    - `public` — доступен везде

**Top-level (внешний) класс:**

- `public` — класс доступен из любого пакета.
- package-private (default, без модификатора) — класс доступен только внутри пакета.
- ❌ `private` или `protected` — **нельзя** для top-level класс

### К каким конструкциям Java применим модификатор static?

- полям;
- методам;
- вложенным классам;
- членам секции import;
- блокам инициализации.

### Виды ссылок

[https://habr.com/ru/articles/169883/](https://habr.com/ru/articles/169883/)

1. Strong Reference (Сильная ссылка)
- Это обычные ссылки, которые вы создаёте по умолчанию.
- Пока на объект есть сильная ссылка, сборщик мусора **не удалит** этот объект.
- Пример:

```java
Object obj = new Object();
```

Пока `obj` ссылается на объект, он не будет удалён.

1. Soft Reference (Мягкая ссылка)
- Объект с мягкой ссылкой не будет удалён, пока достаточно памяти.
- Используется для кэширования: объект удаляется только при нехватке памяти.
- Класс: `java.lang.ref.SoftReference`
- Пример

```java
SoftReference<MyObject> softRef = new SoftReference<>(new MyObject());
```

- **Объект с `SoftReference` удаляется только если:**
    - Он **не доступен по сильным ссылкам**,
    - **И JVM чувствует давление по памяти**
        
        (например, нужно освободить место для новых объектов).
        
- **Сортировка soft-ссылок при GC:**
    - JVM **отслеживает последний доступ** к `SoftReference` (через `get()`).
    - Объекты сортируются примерно по **"LRU" принципу** (Least Recently Used).
    - Чем **дольше вы не трогали soft-ссылку**, тем раньше она будет очищена.
- На удаление влияет флаг. `SoftRefLRUPolicyMSPerMB = 1000` (по умолчанию).

`-XX:SoftRefLRUPolicyMSPerMB=<time-in-ms>`

`interval <= free_heap * ms_per_mb`

1. Weak Reference (Слабая ссылка)
- Объект с слабой ссылкой может быть удалён при следующем цикле сборки мусора, даже если на него есть слабые ссылки.
- Используется для реализации слабых коллекций (`WeakHashMap`).
- Класс: `java.lang.ref.WeakReference`
- Пример:

```java
WeakReference<MyObject> weakRef = new WeakReference<>(new MyObject());
```

4. **Phantom Reference (Призрачная ссылка)**
 Жизненный цикл объекта с `PhantomReference` :

- **Ты создаёшь объект и `PhantomReference`** на него
- 🔗 **Удаляешь все сильные ссылки** на `myObject`, он становится **достижим только через PhantomReference**.
- 🗑️ **JVM обнаруживает**, что объект **больше не достижим**, и **готовит его к удалению**
- 📬 JVM **кладёт `PhantomReference` в `ReferenceQueue`**, как сигнал:

> "Этот объект можно считать мертвым, но он ещё не удалён из памяти".
> 
> 
> ❗ *На этом этапе:*
> 
> - `.get()` вернёт `null`,
> - Ты **не можешь получить объект**,
> - Но **JVM ещё не освободила память**, она только пообещала: «этот объект точно больше не нужен».
- Ты (в потоке или через `Cleaner`) **выполняешь логику очистку**
- **JVM окончательно удаляет объект** и саму `PhantomReference` — если она больше нигде не используется.

| `finalize()` | `PhantomReference` |
| --- | --- |
| Объект **всё ещё доступен** в финалайзере | Объект **уже недоступен (`.get() == null`)** |
| Может "воскресить" объект | **Нельзя воскресить**, только реагировать |
| Потенциально мешает GC | Не блокирует GC |

Особенности и важные нюансы

- Объекты с фантомными ссылками **никогда не возвращаются** из `get()` → `phantomRef.get()` всегда возвращает `null`.
- Очистка должна быть **внешней** — объект уже не доступен напрямую.
- Это **низкоуровневый** инструмент, редко используемый напрямую. Лучше предпочитать `try-with-resources`, `Cleaner`, или `ReferenceQueue` через `PhantomReference` только в особых случаях.

Как использовать PhantomReference для очистки ресурсов

1. **Создайте `ReferenceQueue<T>`** — очередь, в которую будут помещены фантомные ссылки на объекты, готовые к удалению.
2. **Создайте `PhantomReference<T>`** на ваш объект, связанный с этой очередью.
3. **Создайте поток/обработчик**, который мониторит `ReferenceQueue` и очищает ресурсы.

- ПРИМЕР ИСПОЛЬЗОВАНИЯ
    
    ```java
    import java.lang.ref.PhantomReference;
    import java.lang.ref.ReferenceQueue;
    import java.util.concurrent.ExecutorService;
    import java.util.concurrent.Executors;
    
    class Resource {
        private final long id;
    
        public Resource(long id) {
            this.id = id;
        }
    
        public void cleanup() {
            System.out.println("Cleaning up resource: " + id);
        }
    
        @Override
        protected void finalize() {
            System.out.println("finalize called for resource: " + id);
        }
    }
    
    class ResourceReference extends PhantomReference<Resource> {
        private final long resourceId;
    
        public ResourceReference(Resource referent, ReferenceQueue<? super Resource> q) {
            super(referent, q);
            this.resourceId = referent.id;
        }
    
        public void cleanup() {
            System.out.println("Cleaning native resource: " + resourceId);
        }
    }
    
    public class PhantomReferenceDemo {
        public static void main(String[] args) throws InterruptedException {
            ReferenceQueue<Resource> queue = new ReferenceQueue<>();
            ExecutorService cleaner = Executors.newSingleThreadExecutor();
    
            Resource res = new Resource(42);
            ResourceReference phantomRef = new ResourceReference(res, queue);
    
            // Запускаем поток очистки
            cleaner.submit(() -> {
                try {
                    ResourceReference ref = (ResourceReference) queue.remove(); // блокируется
                    ref.cleanup();
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                }
            });
    
            // Удаляем все сильные ссылки
            res = null;
    
            System.gc(); // Запрашиваем сборку мусора
    
            Thread.sleep(2000); // Даем время GC
    
            cleaner.shutdown();
        }
    }
    
    ```
    

### Cleaner

[https://dev.to/ahmedjaad/java-cleaners-the-modern-way-to-manage-external-resources-4d4](https://dev.to/ahmedjaad/java-cleaners-the-modern-way-to-manage-external-resources-4d4)

 В JDK `PhantomReference` активно используется в механизме **`java.lang.ref.Cleaner`** — это **современная замена `finalize()`**, введённая начиная с Java 9.

`Cleaner` — это API в JDK, реализованный **на базе `PhantomReference`**, который:

- Позволяет **безопасно регистрировать "очистители"** (cleanup actions),
- Эти действия выполняются **после того, как объект стал недостижимым и прошёл финализацию**,
- И при этом **не мешают GC** (в отличие от `finalize()`).

| Finalizers | Cleaners |
| --- | --- |
| Finalizers are invoked by one of Garbage Collector’s threads, you as
 a programmer don’t have control over what thread will invoke your 
finalizing logic | Unlike with finalizers, with Cleaners, programmers can opt to have control over the thread that invokes the cleaning logic. |
| Finalizing logic is invoked when the object is actually being collected by GC | Cleaning logic is invoked when the object becomes ***Phantom Reachable***, that is our application has no means to access it anymore |
| Finalizing logic is part of the object holding the resources | Cleaning logic and its state are encapsulated in a separate object. |
| No registration/deregistration mechanism | Provides means for registering cleaning actions and explicit invocation/deregistration |

```java
public class ResourceHolder {

    private final Cleaner.Cleanable cleanable;
    private final ExternalResource externalResource;

    public ResourceHolder(ExternalResource externalResource) {
        cleanable = AppUtil.getCleaner().register(this, new CleaningAction(externalResource));
        this.externalResource = externalResource;
    }

//    You can call this method whenever is the right time to release resource
    public void releaseResource() {
        cleanable.clean();
    }

    public void doSomethingWithResource() {
        System.out.printf("Do something cool with the important resource: %s \n", this.externalResource);
    }

    static class CleaningAction implements Runnable {
        private ExternalResource externalResource;

        CleaningAction(ExternalResource externalResource) {
            this.externalResource = externalResource;
        }

        @Override
        public void run() {
//          Cleaning up the important resources
            System.out.println("Doing some cleaning logic here, releasing up very important resource");
            externalResource = null;
        }
    }

    public static void main(String... args) {
        ResourceHolder resourceHolder = new ResourceHolder(new ExternalResource());
        resourceHolder.doSomethingWithResource();
/*
        After doing some important work, we can explicitly release
        resources/invoke the cleaning action
*/
        resourceHolder.releaseResource();
//      What if we explicitly invoke the cleaning action twice?
        resourceHolder.releaseResource();
    }
}
```

### Сборщик мусора (garbage collector)

[https://javarush.com/quests/lectures/questservlets.level18.lecture03](https://javarush.com/quests/lectures/questservlets.level18.lecture03)

Более полная

[https://vc.ru/dev/397062-sborka-musora-v-java-chto-eto-takoe-i-kak-rabotaet-v-jvm](https://vc.ru/dev/397062-sborka-musora-v-java-chto-eto-takoe-i-kak-rabotaet-v-jvm)

| GC | Особенности | Подходит для |
| --- | --- | --- |
| **Serial GC** | Однопоточный, простая реализация | Приложения с небольшим объемом памяти |
| **Parallel GC** (по умолчанию до Java 8) | Многопоточная сборка мусора | Высокопроизводительные приложения |
| **CMS (Concurrent Mark-Sweep)** | Сборка с минимальными паузами | Интерфейсные и интерактивные приложения |
| **G1 GC** (по умолчанию с Java 9) | Делит кучу на регионы, предсказуемые паузы | Большие хипы, низкие паузы |
| **ZGC** и **Shenandoah** | Очень низкие паузы, работа почти без остановок | Реальное время, крупные системы (Java 11+) |

![jvm-memory-areas](../assets/jvm-memory-areas.jpeg)

[https://habr.com/ru/articles/681256/](https://habr.com/ru/articles/681256/)

Основные области памяти JVM

1. **Heap (куча)**
    - Основное место для **объектов** (`new Object()`, `ArrayList`, `String` и др.).
    - Управляется сборщиком мусора (Garbage Collector).
    - Разделяется на поколения:
        - **Young Generation** — новые объекты, часто создаются и быстро удаляются.
        - **Old Generation (Tenured)** — "долгоживущие" объекты.
        - **Metaspace (ранее PermGen)** — хранение метаданных классов (не в куче).
2. **Stack (стек)**
    - Хранит **локальные переменные** методов и ссылки на объекты.
    - Каждому потоку JVM выделяет свой стек.
    - Авто-очищается при выходе из метода.
    - Примитивы и ссылки, а не сами объекты (объекты всегда в heap).
3. **Method Area / Metaspace**
    - Хранение **метаданных классов**, статических переменных, констант.
    - В Java 8+ используется **Metaspace**, которая расширяется автоматически (не в куче, в native memory).
4. **Native memory / Direct memory**
    - Используется JVM и нативными библиотеками (например, `ByteBuffer.allocateDirect`).
    - Не управляется GC.
5. **Code Cache**
    - Хранит JIT-компилированный байткод.

### Уровни компиляции

https://habr.com/ru/articles/536288/

| Уровень | Название | Описание |
| --- | --- | --- |
| **0** | Интерпретация | Код выполняется интерпретатором без компиляции. Быстро запускается, но медленно работает. |
| **1** | C1 без профилирования | Быстрая JIT-компиляция (client compiler) без сложных оптимизаций. Хорошо для короткоживущих методов. |
| **2** | C1 с профилированием | Код компилируется C1 и собирает статистику (например, частоту вызовов). Это готовит почву для более глубокой оптимизации. |
| **3** | Неофициальный (внутренний) | Используется для передачи методов от C1 к C2 с полной информацией. Важен для внутренней работы JVM. |
| **4** | C2-компиляция | Самая продвинутая JIT-компиляция (server compiler). Использует данные профилирования для мощных оптимизаций. Отлично подходит для долгоживущего и часто вызываемого кода. |

| Вид | Когда работает | Преимущества | Недостатки |
| --- | --- | --- | --- |
| **javac** | До запуска | Универсальность, переносимость | Требуется JVM для запуска |
| **Интерпретация** | Во время выполнения | Быстрый старт | Медленно |
| **JIT** | Во время выполнения | Быстро после разогрева | Медленный старт |
| **Tiered** | Во время выполнения | Баланс скорости старта и работы | Немного сложнее |
| **AOT** | До выполнения | Быстрый старт | Потеря части динамических оптимизаций |

**JIT-компиляция (Just-In-Time Compilation)**

- Выполняется **во время выполнения программы (runtime)**.
- Конвертирует часто используемый байт-код в **машинный код**.
- Работает в JVM через компиляторы **C1 (Client)** и **C2 (Server)**.
- Основной способ достижения **высокой производительности** Java-программ.

**Tiered Compilation (многоуровневая компиляция)**

- Комбинирует **интерпретацию**, **C1**, и **C2** компиляции.
- Включена **по умолчанию с Java 8**.
- Преимущества:
    - Быстрый запуск (через C1).
    - Профилирование поведения.
    - Глубокая оптимизация (через C2).

**AOT-компиляция (Ahead-Of-Time Compilation)**

- Компиляция **байт-кода в машинный код** заранее (до выполнения).
- Поддерживается с Java 9 через `jaotc` (экспериментально).
- Используется для ускорения старта приложений и уменьшения нагрузки на JIT.

### **Статическое связывание (static binding)**

✅ Применяется к:

- `static` методам
- `private` методам
- `final` методам
- перегрузке методов (overloading)
- полям (переменным), включая `static`

📌 Java **уже на этапе компиляции знает**, какой метод будет вызван, потому что он не может быть переопределён.

### **Динамическое связывание (dynamic binding)**

✅ Применяется к:

- нестатическим (обычным) методам
- механизмам **переопределения (overriding)**

### `Static import`

`static import` в Java — это механизм, позволяющий импортировать **статические члены класса** (переменные и методы), чтобы использовать их **без указания имени класса**.

### Затенение метода

В Java **затенение (shadowing)** статического метода — это ситуация, когда **подкласс определяет статический метод с таким же именем и сигнатурой**, как у суперкласса. Это **не является переопределением**, а именно **затенением**.

```java
class Parent {
    static void sayHello() {
        System.out.println("Hello from Parent");
    }
}

class Child extends Parent {
    static void sayHello() {
        System.out.println("Hello from Child");
    }
}

public class Main {
    public static void main(String[] args) {
        Parent p = new Child();
        p.sayHello();         // "Hello from Parent"

        Child.sayHello();     // "Hello from Child"
        Parent.sayHello();    // "Hello from Parent"
    }
}
```

- `p.sayHello()` вызывает `Parent.sayHello()` — даже если `p` ссылается на `Child`.
- Это поведение **не полиморфное**, потому что статические методы **не переопределяются**, они **связываются во время компиляции**.

### Как получить доступ к переопределенным методам родительского класса?

С помощью ключевого слова super мы можем обратиться к любому члену родительского
класса – методу или полю, если они не определены с модификатором private.
super.method();

```java
public class Solution {
    private Object object1 = new Object();
    private Object object2 = new Object();

    public void doSomething1() {
        synchronized (object1) {
            System.out.println("doSomething1");
        }
    }

    public void doSomething2() {
        synchronized (object2) {
            System.out.println("doSomething2");
        }
    }
}
```

### Dynamic Proxy в Java

```java
public interface HelloService {
    void sayHello(String name);
}

import java.lang.reflect.InvocationHandler;
import java.lang.reflect.Method;

public class HelloInvocationHandler implements InvocationHandler {
    private Object target;

    public HelloInvocationHandler(Object target) {
        this.target = target;
    }

    @Override
    public Object invoke(Object proxy, Method method, Object[] args) throws Throwable {
        System.out.println("До вызова метода: " + method.getName());
        Object result = method.invoke(target, args);
        System.out.println("После вызова метода: " + method.getName());
        return result;
    }
}

public class HelloServiceImpl implements HelloService {
    @Override
    public void sayHello(String name) {
        System.out.println("Привет, " + name);
    }
}

import java.lang.reflect.Proxy;

public class Main {
    public static void main(String[] args) {
        HelloService realService = new HelloServiceImpl();

        HelloService proxyInstance = (HelloService) Proxy.newProxyInstance(
            HelloService.class.getClassLoader(),
            new Class[]{HelloService.class},
            new HelloInvocationHandler(realService)
        );

        proxyInstance.sayHello("Мир");
    }
}

```

Ограничения

- Прокси может работать **только с интерфейсами**.
- Для классов (без интерфейсов) используется библиотека CGLIB или инструменты вроде ByteBuddy.

В стандартной реализации через `InvocationHandler` (динамические прокси в Java SE) — **нельзя задать отдельный хендлер для каждого метода напрямую**. Есть только **один метод**:
Он **универсальный** и вызывается для **всех методов интерфейса**, поэтому если ты хочешь "разделить" поведение по методам — это нужно делать **внутри `invoke()` вручную**, проверяя имя метода или сам объект `Method`.

### класс String

| Тип строки | Попадает в String Pool? |
| --- | --- |
| Строковые литералы | Да |
| Константные выражения на этапе компиляции | Да |
| Строки с вызовом `.intern()` | Да |
| Новые объекты `new String()` | Нет |
| Runtime-конкатенация без `.intern()` | Нет |

### Что такое AOP?

[https://javarush.com/groups/posts/3137-chto-takoe-aop-osnovih-aspektno-orientirovannogo-programmirovanija](https://javarush.com/groups/posts/3137-chto-takoe-aop-osnovih-aspektno-orientirovannogo-programmirovanija)

**Наследуются ли в java аннотации?**

По умолчанию наследоваться не будет. Однако, если аннотация помечена как [Inherited](http://docs.oracle.com/javase/7/docs/api/java/lang/annotation/Inherited.html?is-external=true), то наследуется. Так как чаще всего аннотации не наследуются, то можно  использоваться вспомагательные средства для поиска аннотаций у класса и  его родителей, например библиотека Spring Core содержит методы [findAnnotations](http://docs.spring.io/spring-framework/docs/3.2.x/javadoc-api/org/springframework/core/annotation/AnnotationUtils.html#findAnnotation(java.lang.reflect.Method,%20java.lang.Class)) для поиска конкретных аннотаций у класса  (или его родителей) или метода (или методов родителя которые переопределенны данным методом). [ссылка](https://qna.habr.com/q/352301)

Prepared Statement в СУБД и JDBC ([https://en.wikipedia.org/wiki/Prepared_statement](https://en.wikipedia.org/wiki/Prepared_statement) и [https://docs.oracle.com/javase/tutorial/jdbc/basics/prepared.html#overview_ps](https://docs.oracle.com/javase/tutorial/jdbc/basics/prepared.html#overview_ps) )

### IO and NIO (non-blocking IO)

| Характеристика | IO | NIO |
| --- | --- | --- |
| Тип ввода-вывода | Блокирующий | Неблокирующий/асинхронный |
| Модель работы | Потоковая (Stream) | Каналы, буферы, селекторы |
| Масштабируемость | Низкая (много потоков) | Высокая (несколько каналов) |
| Использование | Простые задачи | Высоконагруженные приложения |
| Сложность | Простая | Более сложная |

### Stream API

https://medium.com/@ravibiswas0909/how-java-stream-api-works-under-the-hood-explained-like-never-before-7416948277c3

[https://developer.ibm.com/articles/j-java-streams-3-brian-goetz/](https://developer.ibm.com/articles/j-java-streams-3-brian-goetz/)

Java Stream API — это мощный инструмент, введённый в Java 8, который позволяет работать с коллекциями и другими источниками данных в функциональном стиле. Он помогает писать более компактный и читаемый код для обработки данных.

Методы класса `Stream` можно разделить на промежуточные (intermediate, non‑terminal) и конечные (terminal).

```java
import java.util.Arrays;
import java.util.List;

public class StreamExample {
public static void main(String[] args) {
List<String> names = Arrays.asList("Anna", "Bob", "Charlie", "David");
```
    names.stream() // создаём поток из списка
         .filter(name -> name.startsWith("A")) // фильтруем имена, начинающиеся на "A"
         .map(String::toUpperCase) // преобразуем в верхний регистр
         .forEach(System.out::println); // выводим результат
}
```
}
```

Stream API не меняет исходную коллекцию — операции над стримом создают новые потоки или результаты, а исходная коллекция остаётся неизменной

1. **Stream — это не коллекция, а цепочка операций**
- Stream — это **последовательность элементов**, которые можно обработать функциональными операциями.
- Он не хранит данные, а **доставляет их из источника (например, коллекции)** и пропускает через цепочку промежуточных операций.
1. **Ленивая обработка**
- Промежуточные операции (`filter`, `map` и т.д.) **ленивы** — они не выполняются сразу, а только создают объект Stream с информацией о том, что надо сделать.
- Терминальная операция (`collect`, `forEach`, `reduce`) запускает всю цепочку и начинает «тянуть» элементы из источника.
1. **Pipeline (конвейер) операций**
- Каждый Stream содержит **цепочку промежуточных операций**.
- Когда вызывается терминальная операция, начинается проход по элементам источника.
- Для каждого элемента выполняются все операции последовательно (конвейер).

### Date, Calendar, LocalDate, `SimpleDateFormat, DateTimeFormatter`

[https://javarush.com/quests/lectures/questsyntaxpro.level16.lecture01](https://javarush.com/quests/lectures/questsyntaxpro.level16.lecture01)

❌ Основные недостатки `java.util.Date`:

1. **Многие методы устарели (`@Deprecated`)**
- Методы вроде `getYear()`, `getMonth()`, `getDay()` и т.д. помечены как устаревшие.
- Эти методы были плохо спроектированы (например, `getMonth()` возвращает значения от 0 до 11, а `getYear()` — количество лет с 1900 года).
1. **Неудобная работа с календарными операциями**
- `Date` не предоставляет удобных способов добавить дни, месяцы, сравнивать только даты без времени и т.д.
- Для этих операций приходится использовать дополнительный класс `Calendar`, который тоже не очень удобен.
1. `Date` **мутабельный** (его можно изменить после создания), что делает его **непотокобезопасным** и неудобным при работе в многопоточной среде

Calendar

✅ Преимущества `Calendar`

❌ Недостатки `Calendar`

| Преимущество | Пояснение |
| --- | --- |
| ✅ **Гибкость** | Поддерживает работу с разными полями: год, месяц, день, час и т.д. |
| ✅ **Поддержка разных календарей** | Например, можно использовать `GregorianCalendar`, `BuddhistCalendar` и др. |
| ✅ **Работа с часовыми поясами** | Можно задавать и изменять `TimeZone` |
| ✅ **Манипуляции с датой и временем** | Легко добавить/вычесть дни, месяцы и т.д. с помощью методов `add()` и `roll()` |

| Недостаток | Пояснение |
| --- | --- |
| ❌ **Сложность и запутанность API** | Использует магические константы (`Calendar.YEAR`, `Calendar.MONTH`, и т.д.) |
| ❌ **Непоследовательное поведение** | Месяцы считаются с 0 (`JANUARY = 0`), что часто приводит к ошибкам |
| ❌ **Мутабельность** | Объект можно менять, что делает его небезопасным в многопоточности |
| ❌ **Устаревший подход** | С приходом `java.time` он стал избыточным и не рекомендован к использованию |
| ❌ **Неудобное форматирование/парсинг** | Требует дополнительных классов (`SimpleDateFormat`, `DateFormat`), которые сами по себе устарели |

Классы Date и Calendar предоставляют точность до миллисекунд.

Преимущества `java.time` API

- ✅ Иммутабельность (все классы неизменяемы и потокобезопасны)
- ✅ Удобный и чистый API
- ✅ Поддержка временных зон
- ✅ Чёткое разделение ответственности (`LocalDate`, `Instant`, `ZonedDateTime` и т.д.)
- ✅ Совместим с ISO-8601 (международный стандарт)

| Фактор | `SimpleDateFormat` | `DateTimeFormatter` |
| --- | --- | --- |
| Потокобезопасность | ❌ Нет | ✅ Да |
| Иммутабельность | ❌ Нет | ✅ Да |
| Поддержка локалей/таймзон | ✅ Да | ✅ Да (и удобнее) |
| Подходит для кэширования | ❌ Только через `ThreadLocal` | ✅ Прямо как `static final` поле |

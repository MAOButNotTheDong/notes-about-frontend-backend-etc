# Core

## Содержание

- [@SpringBootApplication](#springbootapplication)
- [Жизненный цикл создания applicationcontext](#жизненный-цикл-создания-applicationcontext)
- [Этап инициализации bean-компонента](#этап-инициализации-bean-компонента)
- [BeanPostProcessor postProcessBeforeInitialization() and After()](#beanpostprocessor-postprocessbeforeinitialization-and-after)
- [Cпособы добавления бинов в контекст Spring](#cпособы-добавления-бинов-в-контекст-spring)
- [Способы связывания бинов (DI, bean)](#способы-связывания-бинов-di-bean)
- [Какой из нескольких бинов одного типа фреймворк выберет для внедрения?](#какой-из-нескольких-бинов-одного-типа-фреймворк-выберет-для-внедрения)
- [Как разрешить цикличную зависимость?](#как-разрешить-цикличную-зависимость)
- [Виды Scope](#виды-scope)
- [Различия между BeanFactory and ObjectFactory в Spring](#различия-между-beanfactory-and-objectfactory-в-spring)
- [Spring Framework `BeanFactory` и `ApplicationContext`](#spring-framework-beanfactory-и-applicationcontext)
- [ApplicationEvent](#applicationevent)
- [`ResourceLoader`](#resourceloader)
- [Aspect](#aspect)

### @SpringBootApplication

Что включает в себя `@SpringBootApplication`

```java
@Configuration          // Указывает, что класс содержит @Bean методы
@EnableAutoConfiguration // Включает автонастройку Spring Boot
@ComponentScan          // Сканирует компоненты в текущем пакете и подпакетах

@SpringBootApplication
public class MyApp {
    public static void main(String[] args) {
        SpringApplication.run(MyApp.class, args);
    }
}
```

Этот класс будет:

- стартовой точкой запуска,
- сканировать компоненты в своём пакете (и подпакетах),
- автоматически настраивать всё (дата-сорсы, MVC, security и т.п.), если нужные библиотеки есть в classpath.

### Жизненный цикл создания applicationcontext

[Spring-потрошитель: жизненный цикл Spring Framework](https://habr.com/ru/articles/720794/)

1. Создание экземпляра контекста
2. Регистрация BeanDefinition (Контекст сканирует аннотации (`@Component`, `@Configuration`, `@Bean`), XML или другие источники и регистрирует метаданные бинов в `BeanDefinitionRegistry`.) 

**Загрузка BeanDefinition'ов**

- Парсятся аннотации (`@Component`, `@Bean`, `@Import`, `@PropertySource` и др.).
- Создаются `BeanDefinition`'ы — метаданные о будущих бинах.
- Эти определения сохраняются в `BeanDefinitionRegistry`.
1. Выполнение `BeanDefinitionRegistryPostProcessor` . 
- Это первый extension-поинт.
- Здесь можно **динамически добавить бин-определения**, например, через `registry.registerBeanDefinition(...)`.
1. Выполнение `BeanFactoryPostProcessor` 
- Здесь можно **изменить `BeanDefinition`'ы до создания бинов**.
- Например, изменить значения пропертей, зависимости и т.д.

Позволяет изменить уже зарегистрированные BeanDefinition (например, подменить свойства).

1. Регистрация `BeanPostProcessor`
Эти бины будут применяться к каждому создаваемому бинy для до- и после-обработки
2. Инициализация инфраструктурных бинов
3. **Создание singleton-бинов**
- Все бины со scope `singleton` создаются (если не `lazy`).
- Внутри этого этапа:
    1. Конструктор или `@PostConstruct`
    2. Внедрение зависимостей (`@Autowired`, `@Value`)
    3. `BeanPostProcessor.beforeInitialization()`
    4. `@PostConstruct`, `InitializingBean.afterPropertiesSet()`
    5. `BeanPostProcessor.afterInitialization()`
1. **Готовность контекста**

Контекст полностью инициализирован, бины готовы к использованию

### **Этап инициализации bean-компонента**

1. `BeanFactory` создает bean-компонент
2. Срабатывает статический блок инициализации
3. Срабатывает не статический блок инициализации
4. Внедрение зависимостей на основе конструктора
5. Внедрение зависимостей на основе `setter`ов
6. Отрабатывают методы стандартного набора `*Aware` интерфейсов
7. `BeanPostProcessor#postProcessBeforeInitialization` обрабатывает bean-компонент
8. `InitDestroyAnnotationBeanPostProcessor#postProcessBeforeInitialization` вызывает методы обратного вызова, помеченные аннотацией `@PostConstruct`
9. `BeanFactory` вызывает метод `InitializingBean#afterPropertiesSet`
10. `BeanFactory` вызывает метод обратного вызова, зарегистрированный как `initMethod`
11. `BeanPostProcessor#postProcessAfterInitialization` обрабатывает bean-компонент

1. Instantiate bean
2. Inject dependencies
3. Call aware interfaces (BeanName, BeanFactory, ApplicationContext)
4. Call BeanPostProcessor before init
5. Run init methods (@PostConstruct, afterPropertiesSet)
6. Call BeanPostProcessor after init
7. Bean is ready!

### BeanPostProcessor postProcessBeforeInitialization() and After()

Use Cases for `postProcessBeforeInitialization()`

Common Use Cases:

1. **Custom Annotation Processing**
    - Scan bean fields/methods for your custom annotations before init.
    - Example: initializing resources annotated with `@MyInit`
2. **Field Validation**
    - Check if required fields are set before the bean is initialized.
    - Throw exceptions early to prevent incomplete beans.
3. **Logging Bean Init**
    - Log or track which beans are being initialized for debug/monitoring.
4. **Inject Default Values**
    - Populate unset properties with defaults before init methods run.

Use Cases for `postProcessAfterInitialization()`

Common Use Cases:

1. **AOP Proxies**
    - Wrap beans with dynamic proxies (e.g., for logging, security, transactions).
    - Spring AOP and @Transactional use this mechanism.
2. **Bean Decorators**
    - Add extra behavior to methods after bean is initialized.
    - For example, caching wrappers.
3. **Monitoring / Metrics**
    - Attach metrics collectors to methods or inject performance tracking logic.
4. **Custom Bean Wrapping**
    - Swap the original bean with a subclass or modified instance.

| Hook | Timing | Typical Usage |
| --- | --- | --- |
| `postProcessBeforeInitialization` | Before `@PostConstruct`, etc. | Early checks, annotation handling |
| `postProcessAfterInitialization` | After full init | Proxying, wrapping, AOP |

### Cпособы добавления бинов в контекст Spring

| Метод | Когда использовать |
| --- | --- |
| `@Component`, `@Service` | Для обычных компонентов, сервисов, контроллеров |
| `@Bean` в `@Configuration` | Когда нужен контроль над созданием бина |
| XML | В легаси проектах или если требуется внешняя конфигурация |
| Programmatic API | Для динамической/условной регистрации |
| Auto-config | В библиотеках и Spring Boot стартер-пакетах |
1. **Аннотации (`@Component`, `@Service`, `@Repository`, `@Controller`)**
- Обнаруживаются с помощью `@ComponentScan`.
- Классы регистрируются как бины автоматически.
1. **Аннотация `@Bean` в конфигурации** 
2. **XML-конфигурация**
3. Программная регистрация через `BeanDefinitionRegistry`
4. **Через Spring Boot auto-configuration**

### Способы связывания бинов (DI, bean)

1. **Конструкторная инъекция** (Constructor Injection)
С Spring 4.3 аннотация `@Autowired` не обязательна, если класс имеет только один конструктор

```java
@Component
public class MyService {
    private final UserRepository userRepository;

    @Autowired
    public MyService(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}
```

2. **Сеттерная инъекция** (Setter Injection)

```java
@Component
public class MyService {
    private UserRepository userRepository;

    @Autowired
    public void setUserRepository(UserRepository userRepository) {
        this.userRepository = userRepository;
    }
}
```

 3. **Полевая инъекция** (Field Injection)

```java
@Component
public class MyService {
    @Autowired
    private UserRepository userRepository;
}
```

4. **Через параметры метода `@Bean`**

```java
@Configuration
public class AppConfig {

    @Bean
    public UserService userService(UserRepository repository) {
        return new UserService(repository);
    }
}
```

5. **С помощью `@Lookup` для прототипов**

```java
@Component
public abstract class MySingleton {

    @Lookup
    public abstract MyPrototypeBean getPrototypeBean();
}
```

Аннотации, используемые для связывания

- `@Autowired` — авто-связывание по типу (можно комбинировать с `@Qualifier`)
- `@Inject` — JSR-330 (аналог `@Autowired`)
- `@Resource` — JSR-250 (связывание по имени)
- `@Value` — внедрение значений из `application.properties`

### Какой из нескольких бинов одного типа фреймворк выберет для внедрения?

1. Идентификатор параметра совпадает с именем одного из бинов, добавленных в контекст. В подобном случае Spring выберет бин с таким же именем, как и у параметра.
2. Идентификатор параметра не совпадает ни с одним из имен бинов, имеющихся в контексте. Тогда можно поступить следующим образом:
• отметить один из бинов как первичный (с помощью аннотации @Primary). В этом случае Spring выберет для внедрения первичный бин;
• выбрать некий бин и отметить его аннотацией @Qualifier, как будет описано далее;
• не делать ничего из выше перечисленного — однако в подобном случае приложение завершится ошибкой и выдаст исключение, сообщающее о том, что в контексте есть несколько бинов одного типа и Spring не может
выбрать один из них

```java
@Configuration
public class ProjectConfig {
    @Bean
    public Parrot parrot1() {
        Parrot p = new Parrot();
        p.setName("Koko");
        return p;
    }
    @Bean
    public Parrot parrot2() {
        Parrot p = new Parrot();
        p.setName("Miki");
        return p;
    }
    @Bean
    public Person person(
            @Qualifier("parrot2") Parrot parrot) {
        Person p = new Person();
        p.setName("Ella");
        p.setParrot(parrot);
        return p;
    }
}

@Component
public class Person {
private String name = "Ella";
private final Parrot parrot;
public Person(@Qualifier("parrot2") Parrot parrot) {
this.parrot = parrot;
}
// геттеры и сеттеры
}
```

### Как разрешить цикличную зависимость?

[Circular Dependencies in Spring](https://www.baeldung.com/circular-dependencies-in-spring)

**Use *@Lazy***

```java
@Component
public class CircularDependencyA {

    private CircularDependencyB circB;

    @Autowired
    public CircularDependencyA(@Lazy CircularDependencyB circB) {
        this.circB = circB;
    }
}
```

**Use *@PostConstruct***

```java
@Component
public class CircularDependencyA {

    @Autowired
    private CircularDependencyB circB;

    @PostConstruct
    public void init() {
        circB.setCircA(this);
    }

    public CircularDependencyB getCircB() {
        return circB;
    }
}

@Component
public class CircularDependencyB {

    private CircularDependencyA circA;
	
    private String message = "Hi!";

    public void setCircA(CircularDependencyA circA) {
        this.circA = circA;
    }
	
    public String getMessage() {
        return message;
    }
}
```

### Виды Scope

| Scope | Область действия | Создание экземпляра | Где используется |
| --- | --- | --- | --- |
| `singleton` | Один экземпляр на контейнер | При запуске приложения | Везде (по умолчанию) |
| `prototype` | Новый каждый раз | При каждом `getBean()` | Специальные случаи |
| `request` | Один на HTTP-запрос | На каждый запрос | Web-приложения |
| `session` | Один на HTTP-сессию | На каждого пользователя | Web-приложения |
| `application` | Один на приложение (сервер) | При старте сервера | Web-приложения |
| `websocket` | Один на соединение WebSocket | На каждое WebSocket-соединение | WebSocket-приложения |

Различия между `singleton` и `application`

[https://stackoverflow.com/questions/49819633/spring-singleton-scope-vs-application-scope](https://stackoverflow.com/questions/49819633/spring-singleton-scope-vs-application-scope)

[scope-applcation-example.zip](../assets/scope-applcation-example.zip)

![singleton-vs-applicationscoped](../assets/singleton-vs-applicationscoped.jpg)

Injecting Prototype Beans into a Singleton

[https://habr.com/ru/articles/782656/](https://habr.com/ru/articles/782656/)

[https://www.baeldung.com/spring-inject-prototype-bean-into-singleton](https://www.baeldung.com/spring-inject-prototype-bean-into-singleton)
В Spring, когда у тебя есть бин с **scope = singleton**, и ты хочешь **внедрить бин с prototype scope**, просто автосвязывание (`@Autowired`) **не решит проблему** — prototype бин создастся **один раз при создании singleton**, и дальше будет использоваться один и тот же экземпляр.

1. Использование `ObjectFactory` или `Provider`

- Каждый вызов `prototypeBeanFactory.getObject()` создаёт новый prototype бин.
- Аналогично можно использовать `javax.inject.Provider`:

```java
@Component
@Scope("prototype")
public class PrototypeBean {
    public void doSomething() {
        System.out.println("Prototype instance: " + this);
    }
}

@Component
@Scope("singleton")
public class SingletonBean {
    private final ObjectFactory<PrototypeBean> prototypeBeanFactory;

    @Autowired
    public SingletonBean(ObjectFactory<PrototypeBean> prototypeBeanFactory) {
        this.prototypeBeanFactory = prototypeBeanFactory;
    }

    public void usePrototype() {
        PrototypeBean prototypeBean = prototypeBeanFactory.getObject();
        prototypeBean.doSomething();
    }
}

@Autowired
private Provider<PrototypeBean> prototypeBeanProvider;

public void usePrototype() {
    PrototypeBean prototypeBean = prototypeBeanProvider.get();
    prototypeBean.doSomething();
}

```

2. Использование `@Lookup` аннотации (рефлексивный вызов)

```java
@Component
@Scope("singleton")
public abstract class SingletonBean {
    
    public void usePrototype() {
        PrototypeBean prototypeBean = getPrototypeBean();
        prototypeBean.doSomething();
    }

    @Lookup
    protected abstract PrototypeBean getPrototypeBean();
}
```

### Различия между BeanFactory and ObjectFactory в Spring

**`BeanFactory`**

**Назначение**:

- Это **основной интерфейс** IoC-контейнера Spring, отвечающий за управление бинами.
- Предоставляет базовую функциональность для работы с бинами: создание, конфигурирование, управление их жизненным циклом.

**Особенности**:

- **Ленивая инициализация** (по умолчанию) – бины создаются только при первом запросе.
- Поддерживает **DI (Dependency Injection)** и **жизненный цикл бинов** (`init`, `destroy`).
- Реализации: `DefaultListableBeanFactory`, `XmlBeanFactory` (устарел), `ApplicationContext` (расширенная версия).

**`ObjectFactory`**

**Назначение**:

- Это **объект-фабрика**, которая **откладывает создание целевого объекта** до вызова метода `getObject()`.
- Используется для **ленивого получения зависимостей** или **создания объектов по требованию**.

**Особенности**:

- **Не является частью IoC-контейнера**, а скорее **прокси**, который откладывает создание объекта.
- Часто используется для **разрешения циклических зависимостей** (`@Lazy` внутри Spring работает схожим образом).
- Spring автоматически внедряет `ObjectFactory` как зависимость, если это требуется.

| Критерий | `BeanFactory` | `ObjectFactory` |
| --- | --- | --- |
| **Роль** | Основной IoC-контейнер Spring | Прокси для ленивого получения объекта |
| **Инициализация бинов** | Управляет созданием и жизненным циклом | Просто возвращает объект по требованию |
| **Использование** | Для доступа к бинам в контейнере | Для ленивого разрешения зависимостей |
| **Где применяется** | В ядре Spring (`ApplicationContext`) | Внедряется как зависимость (`@Autowired`) |
| **Ленивость** | Да (по умолчанию) | Всегда ленивая (только при `getObject()`) |

**Вывод**

- `BeanFactory` – это **контейнер бинов**, управляющий их жизненным циклом.
- `ObjectFactory` – это **прокси-фабрика**, позволяющая отложить создание объекта до момента вызова `getObject()`.

Если нужно **управлять бинами в Spring** – используйте `BeanFactory` (или `ApplicationContext`).

Если нужна **ленивая зависимость** – внедряйте `ObjectFactory`.

### Spring Framework `BeanFactory` и `ApplicationContext`

[https://www.baeldung.com/spring-beanfactory-vs-applicationcontext](https://www.baeldung.com/spring-beanfactory-vs-applicationcontext)

***BeanFactory* loads beans on-demand, while *ApplicationContext* loads all beans at startup**. Thus, *BeanFactory* is lightweight as compared to *ApplicationContext*. Let’s understand it with an example

### ApplicationEvent

- Spring provides an event-driven model for communication between components.
- You can publish events (`ApplicationEvent` or custom events) and listen for them in other parts of your application.
- This helps decouple components and allows asynchronous communication.

Основные применения `ApplicationEvent` в Spring

1. **Взаимодействие между компонентами без сильной связанности (decoupling)**
    
    Когда один компонент должен уведомить другие о каком-то событии, но не должен напрямую знать, кто именно будет реагировать. Например, после успешного создания пользователя можно отправить событие "Пользователь создан", а другие компоненты (логирование, отправка письма, аналитика) сами отреагируют.
    
2. **Асинхронная обработка задач**
    
    Позволяет отделить выполнение основной логики от побочных действий. Например, при заказе товара можно сразу сохранить заказ, а отправку уведомления и обновление складских остатков сделать через события, которые можно запускать асинхронно.
    
3. **Расширение функционала без изменения существующего кода**
    
    Позволяет подключать новые обработчики событий без модификации бизнес-логики — просто подписаться на нужное событие.
    
4. **Реализация паттерна "наблюдатель" (Observer)**
    
    Spring Events — это встроенный механизм реализации Observer-паттерна, где множество слушателей могут реагировать на одно событие.
    
5. **Обработка системных событий**
    
    Spring сам генерирует много событий (например, ContextRefreshedEvent, ContextClosedEvent), на которые можно подписываться, чтобы выполнять действия при старте или остановке приложения.
    

Примеры реальных задач

- Отправка email или SMS после регистрации пользователя.
- Запись аудита (логирование действий пользователей).
- Обновление кэша при изменении данных.
- Синхронизация данных между модулями.
- Триггер бизнес-правил после завершения транзакции.

### `ResourceLoader`

| Префикс | Пример | Источник |
| --- | --- | --- |
| `classpath:` | `classpath:config/app.properties` | Ресурс в classpath |
| `file:` | `file:/etc/app/data.txt` | Файл в файловой системе |
| `http:` / `https:` | `https://example.com/data.json` | Скачиваемый файл по URL |
| (нет префикса) | `data/input.txt` | Интерпретируется относительно текущего контекста |

| Вопрос | Ответ |
| --- | --- |
| Что делает `ResourceLoader`? | Загружает ресурсы из classpath, файлов и URL |
| Что возвращает? | Объект `Resource` |
| Как использовать? | Через внедрение или `@Value` |
| Где полезен? | Чтение конфигураций, шаблонов, файлов и т.п. |

### Aspect

В Spring **аспекты (Aspects)** — это ключевой механизм в реализации **AOP (Aspect-Oriented Programming)**, позволяющий **внедрять сквозную логику** (например, логирование, транзакции, безопасность) **без изменения бизнес-кода**.

**Аспект** — это класс, содержащий **совокупность советов (advice)**, которые могут выполняться:

- до вызова метода
- после вызова метода
- при исключении
- вокруг вызова (до и после)

| Термин | Описание |
| --- | --- |
| **Aspect** | Класс, реализующий сквозную логику |
| **Advice** | Действие, выполняемое в определённое время (до, после и т.д.) |
| **Join point** | Точка в приложении (например, вызов метода), где может быть применён аспект |
| **Pointcut** | Условие, определяющее, где применить аспект |
| **Weaving** | Процесс связывания аспектов с основным кодом |

| Аннотация | Назначение |
| --- | --- |
| `@Aspect` | Делает класс аспектом |
| `@Before` | Выполнить **до вызова** метода |
| `@After` | Выполнить **после завершения** метода (в любом случае) |
| `@AfterReturning` | Выполнить **после успешного завершения** метода |
| `@AfterThrowing` | Выполнить **после выброса исключения** |
| `@Around` | Выполнить **вокруг метода** (до и после, с контролем потока) |
| `@Pointcut` | Определяет **многоразовый шаблон (pointcut)** |

| Аннотация | Описание |
| --- | --- |
| `@EnableAspectJAutoProxy` | Включает поддержку AOP на основе аннотаций (нужно в Java-конфигурации, если не Spring Boot) |
| `@Order` | Указывает порядок применения аспектов (если несколько) |

Распространённые применения:

- Логирование
- Авторизация/аутентификация
- Транзакции
- Валидация
- Кэширование
- Мониторинг и метрики

- Можно создавать разные аннотации для разных аспектов (`@SecuredAction`, `@Monitored`, и т.д.)
- Можно передавать параметры в аннотацию (например, логировать разный уровень)
- Совмещается с `@Order`, чтобы задать приоритет исполнения аспектов

- Примеры кода
    
    ```java
    @Aspect
    @Component
    public class LoggingAspect {
    
        @Pointcut("execution(* com.example.service.*.*(..))")
        public void serviceMethods() {}
    
        @Before("serviceMethods()")
        public void logBefore(JoinPoint joinPoint) {
            System.out.println("Вызов метода: " + joinPoint.getSignature());
        }
    
        @AfterReturning(pointcut = "serviceMethods()", returning = "result")
        public void logAfter(Object result) {
            System.out.println("Метод вернул: " + result);
        }
    
        @AfterThrowing(pointcut = "serviceMethods()", throwing = "ex")
        public void logError(Exception ex) {
            System.out.println("Исключение: " + ex.getMessage());
        }
    }
    
    ```
    
    ```java
    @Aspect
    public class LoggingAspect {
        private Logger logger = Logger.getLogger(LoggingAspect.class.getName());
        @Around("execution(* services.*.*(..))")
        public Object log(ProceedingJoinPoint joinPoint) throws Throwable {
            String methodName =
                    joinPoint.getSignature().getName();
            Object [] arguments = joinPoint.getArgs();
            logger.info("Method " + methodName +
                    " with parameters " + Arrays.asList(arguments) +
                    " will execute");
            Object returnedByMethod = joinPoint.proceed();
            logger.info("Method executed and returned " + returnedByMethod);
            return returnedByMethod;
        }
    }
    ```
    
- Собственные аннотации для аспектов
    
    ```java
    @Target(ElementType.METHOD)
    @Retention(RetentionPolicy.RUNTIME)
    public @interface LoggedAction {
    }
    
    @Aspect
    @Component
    public class LoggedActionAspect {
    
        @Around("@annotation(com.example.annotations.LoggedAction)")
        public Object logExecution(ProceedingJoinPoint joinPoint) throws Throwable {
            String methodName = joinPoint.getSignature().toShortString();
            System.out.println("▶ Начало: " + methodName);
    
            long start = System.currentTimeMillis();
            try {
                Object result = joinPoint.proceed(); // вызов метода
                return result;
            } finally {
                long duration = System.currentTimeMillis() - start;
                System.out.println("⏱ Завершено: " + methodName + " за " + duration + " мс");
            }
        }
    }
    
    @Service
    public class OrderService {
    
        @LoggedAction
        public void createOrder() {
            // бизнес-логика
        }
    }
    
    ```
    

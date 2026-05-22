# Web

## Содержание

- [Сервлеты](#сервлеты)
- [Жизненный цикл сервлета:](#жизненный-цикл-сервлета)
- [MVC](#mvc)
- [Cпособы передачи данных в http запросе](#cпособы-передачи-данных-в-http-запросе)
- [REST](#rest)
- [@RestControllerAdvice](#restcontrolleradvice)
- [FeignClient, RestClient, RestTemplate](#feignclient-restclient-resttemplate)
- [Interceptor](#interceptor)

### Сервлеты

**Сервлеты в Java** — это серверные Java-программы, которые расширяют функциональность веб-сервера. Они используются для создания динамических веб-приложений и обрабатываются на стороне сервера. Сервлеты являются частью спецификации **Java EE (теперь Jakarta EE)**.

Сервлет — это просто объект Java, который напрямую взаимодействует с контейнером сервлетов Когда контейнер получает HTTP-запрос, он вызывает метод объекта сервлета, которому передает этот запрос в виде параметра. Сервлет отправляет ответ клиенту, сделавшему запрос, а метод получает параметр, представляющий собой HTTP-ответ.

Основные характеристики сервлетов:

- Работают на сервере (например, Tomcat, Jetty).
- Реализуются путем расширения абстрактного класса `HttpServlet`.
- Обрабатывают HTTP-запросы и формируют HTTP-ответы.
- Используются для взаимодействия с клиентом через веб-браузер (чаще всего по протоколу HTTP).

```java
import java.io.*;
import javax.servlet.*;
import javax.servlet.http.*;

public class HelloServlet extends HttpServlet {
    protected void doGet(HttpServletRequest request, HttpServletResponse response)
            throws ServletException, IOException {
        response.setContentType("text/html");
        PrintWriter out = response.getWriter();
        out.println("<h1>Hello from Servlet!</h1>");
    }
}

```

### Жизненный цикл сервлета:

1. **Загрузка и инициализация** (`init()`): вызывается один раз при создании сервлета.
2. **Обработка запросов** (`service()` / `doGet()`, `doPost()`, и др.): вызывается при каждом запросе.
3. **Уничтожение** (`destroy()`): вызывается при остановке сервера или выгрузке сервлета.

### MVC

1. Клиент делает HTTP-запрос.
2. Tomcat получает HTTP-запрос клиента и вызывает компонент сервлета, ответственный за его обработку. В случае Spring MVC это сервлет, указанный в конфигурации Spring Boot. Его мы называем сервлетом-диспетчером (dispatcher servlet).
3. Сервлет-диспетчер является точкой входа в веб-приложение Spring. Tomcat вызывает сервлет-диспетчер для всех полученных HTTP-запросов. Его обязанность — управлять запросами в Spring-приложении. Диспетчер должен найти действие контроллера, которое вызывается в ответ на данный запрос, и определить, что следует вернуть клиенту. Этот сервлет еще называют фронтальным контроллером или единой точкой входа (front controller).
4. Сервлет-диспетчер ищет действие контроллера для ответа на запрос. Чтобы определить, какой контроллер нужно вызвать, сервлет делегирует управление компоненту, который называется картой обработчиков (handler mapping). Она находит действие контроллера, связанное с запросом через аннотацию @RequestMapping.
5.  Когда нужное действие контроллера будет найдено, сервлет-диспетчер вызывает его. Если на карте обработчиков не нашлось ни одного действия, связанного с запросом, приложение выдает клиенту HTTP-статус 404 — Not Found. Если же действие есть, контроллер возвращает сервлету-диспетчеру имя страницы, которую нужно отобразить. Ее принято называть представлением (view).
6. В этот момент сервлет-диспетчер должен найти представление, имя которого было предоставлено контроллером, получить содержимое представления и отправить его клиенту Сервлет-диспетчер делегирует обязанность получить содержимое компоненту, который называется арбитром представлений (view resolver).
7. Сервлет-диспетчер возвращает сгенерированное представление клиенту в виде HTTP-ответа.

Картинка с пунктами не совпадает

![mvc-request-lifecycle](../assets/mvc-request-lifecycle.png)

![mvc-dispatcher-flow](../assets/mvc-dispatcher-flow.jpg)

```java
@Controller
public class MainController {
    @RequestMapping("/home")
    public String home(
            @RequestParam(required = false) String name,
            @RequestParam(required = false) String color,
            Model page) {
        page.addAttribute("username", name);
        page.addAttribute("color", color);
        return "home.html";
    }
}
По умолчанию параметр запроса является обязательным Если клиент не передает
значение для него, сервер возвращает HTTP-статус 400 Bad Request Чтобы значение
перестало быть обязательным, нужно явно прописать это в аннотации с помощью
дополнительного атрибута: @RequestParam(optional=true)

@Controller
public class MainController {
    @RequestMapping("/home/{color}")
    public String home(
            @PathVariable String color,
            Model page) {
        page.addAttribute("username", "Katy");
        page.addAttribute("color", color);
        return "home.html";
    }
}

http://localhost:8080/home/blue
http://localhost:8080/home/red
http://localhost:8080/home/green
```

### Cпособы передачи данных в http запросе

1. **Через URL (Query-параметры)**

`http://localhost:8080/home?color=blue`

`GET /search?q=websocket&page=2 HTTP/1.1`
Параметры `q` и `page` передаются в URL после `?`.

1. **В теле запроса (Body)**

Обычно с методами `POST`, `PUT`, `PATCH`.

В теле можно передавать данные в разных форматах:

a) **application/x-www-form-urlencoded**

- Классический способ (например, формы HTML).

`name=Ivan&age=25`

b) **application/json**

- Для передачи структурированных данных.

```json
{
  "name": "Ivan",
  "age": 25
}
```

1.  **В заголовках (Headers)**

Используется для передачи метаинформации: токенов, идентификаторов и др.

`Authorization: Bearer your_token
Content-Type: application/json`

1. **В пути (URL Path Parameters). Переменные пути**

`http://localhost:8080/home/blue`

`GET /users/123/orders`

### REST

![mvc-request-flow-ru](../assets/mvc-request-flow-ru.png)

```java
/*С помощью аннотации @Controller обозначаем, что данный класс является контроллером Spring MVC */
@Controller
public class HelloController {

//С помощью аннотации @GetMapping связываем HTTP-метод GET и путь с действием контроллера
    @GetMapping("/hello")
/*С помощью аннотации @ResponseBody сообщаем диспетчеру сервлетов, что этот метод возвращает
не имя представления, а непосредственно HTTP-ответ */
    @ResponseBody
    public String hello() {
        return "Hello!";
    }
}
```

```java
//Вместо повторения аннотации @ResponseBody перед каждым методом, заменяем @Controller на @RestController
@RestController
public class HelloController {
    @GetMapping("/hello")
    public String hello() {
        return "Hello!";
    }
    @GetMapping("/ciao")
    public String ciao() {
        return "Ciao!";
    }
}
```

```java
@RestController
public class CountryController {
    @GetMapping("/france")
    public ResponseEntity<Country> france() {
        Country c = Country.of("France", 67);
        return ResponseEntity
                .status(HttpStatus.ACCEPTED)
                .header("continent", "Europe")
                .header("capital", "Paris")
                .header("favorite_food", "cheese and wine")
                .body(c);
    }
}
```

### @RestControllerAdvice

`@RestControllerAdvice` — это специализированная аннотация в Spring, которая сочетает в себе:

- `@ControllerAdvice` — механизм глобальной обработки исключений, привязки данных, и логики, применяемой ко всем контроллерам.
- `@ResponseBody` — автоматическая сериализация возвращаемых объектов в JSON (или другой формат ответа).

```java
@RestControllerAdvice
public class GlobalExceptionHandler {

    @ExceptionHandler(IllegalArgumentException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public Map<String, String> handleIllegalArgument(IllegalArgumentException ex) {
        return Map.of("error", ex.getMessage());
    }

    @ExceptionHandler(Exception.class)
    @ResponseStatus(HttpStatus.INTERNAL_SERVER_ERROR)
    public Map<String, String> handleAll(Exception ex) {
        return Map.of("error", "Unexpected error: " + ex.getMessage());
    }
}

```

### FeignClient, RestClient, RestTemplate

| Характеристика | **RestTemplate** | **RestClient** (Spring 6+) | **FeignClient** (Spring Cloud) |
| --- | --- | --- | --- |
| 🧵 Асинхронность | ❌ Блокирующий | ❌ Блокирующий | ❌ Блокирующий (можно с async) |
| 📦 Входит в Spring Boot | ✅ (до 3.x, потом устарел) | ✅ (начиная с Spring Boot 3) | ❌ (нужен Spring Cloud) |
| 📆 Статус | ❌ Устаревает | ✅ Современный аналог | ✅ Популярен в микросервисах |
| 🧠 API стиль | Императивный | Современный императивный | Декларативный интерфейс |
| 🧩 Расширяемость | Умеренная | Хорошая (builder, interceptors) | Отличная (fallback, retry и т. д.) |
| ⚙️ Конфигурация | Ручная | Fluent API (builder) | Аннотации + Spring Cloud настройки |
| 🔄 Ретрай, fallback | Ручная | Ручная | Встроено (Resilience4j, Hystrix) |
| 🔐 Авторизация/заголовки | Ручная | Удобнее с builder | Удобно через `RequestInterceptor` |
| 📚 Документация/поддержка | Устаревшая | Новая и активно поддерживается | Отличная (в контексте Spring Cloud) |
| 🧪 Удобство тестирования | Среднее | Хорошее | Отличное (интерфейсы легко мокаются) |

### Interceptor

В Spring **интерсептор (interceptor)** — это компонент, который перехватывает HTTP-запросы **до и/или после** того, как они обрабатываются контроллерами. Он используется в контексте Spring MVC и работает **на уровне DispatcherServlet**, не путать с фильтрами (`Filter`) или аспектами (`@Aspect`).

Зачем нужен интерсептор?

- Логирование запросов и ответов;
- Авторизация/аутентификация;
- Проверка токенов или прав доступа;
- Изменение запроса или добавление атрибутов;
- Замер времени выполнения.

# Hibernate: связи и ключи (типы связей, mappedBy, @Column, @MapsId, @Access, составной ключ, @JoinTable, @OrderBy)

## Содержание

- [Зачем нужен ManyToOne, если есть OneToMany?](#зачем-нужен-manytoone-если-есть-onetomany)
- [Зачем нужен `mappedBy`?](#зачем-нужен-mappedby)
- [параметр optional](#параметр-optional)
- [Основные параметры `@Column`](#основные-параметры-column)
- [@MapsId](#mapsid)
- [Для чего нужна аннотация Access?](#для-чего-нужна-аннотация-access)
- [Составной ключ в hibernate](#составной-ключ-в-hibernate)
- [Допустимые типы для первичного ключа](#допустимые-типы-для-первичного-ключа)
- [@JoinTable](#jointable)
- [Аннотации @OrderBy и @OrderColum](#аннотации-orderby-и-ordercolum)

| Задача | Связь |
| --- | --- |
| Пользователь и профиль (1:1) | `@OneToOne` |
| Отдел и сотрудники (1:N) | `@OneToMany` + `@ManyToOne` |
| Заказы клиента (N:1) | `@ManyToOne` |
| Студенты и курсы (N:M) | `@ManyToMany` |

Что значит "владелец"?

**Владелец** (owning side) — это сторона, которая:

- содержит `@JoinColumn`
- контролирует внешний ключ (FK)
- участвует в каскадных операциях
- определяет, будет ли Hibernate обновлять/вставлять связь

В аннотации `@OneToOne` **владелец связи** — это **та сторона, у которой прописан `@JoinColumn`**. Именно она управляет внешним ключом в базе данных.

### Зачем нужен ManyToOne, если есть OneToMany?

**`@ManyToOne` — владеющая сторона**, через которую Hibernate создаёт **внешний ключ (foreign key)** в БД.

- `@ManyToOne` — связь с **одним родителем** (многие → один)
- `@OneToMany` — связь с **множеством детей** (один → многие)

| Тип связи | FK где? | Нужна join-таблица? |
| --- | --- | --- |
| `@ManyToOne` | Указывает FK | ❌ Нет |
| `@OneToMany` без `mappedBy` | Не знает, где FK | ✅ Да (join table) |
| `@OneToMany(mappedBy = "...")` | Использует `@ManyToOne` | ❌ Нет |

Вывод:

- ✅ **`@ManyToOne` — основа связи**, именно она создаёт внешний ключ.
- ✅ **`@OneToMany(mappedBy = ...)` — "обратная" сторона**, используется только для доступа из родителя.
- ❌ Только `@OneToMany` без `@ManyToOne` = **join-таблица → неэффективно и неинтуитивно**.

### Зачем нужен `mappedBy`?

`mappedBy` — это **атрибут аннотации** (`@OneToOne`, `@OneToMany` и т.д.), который указывает, **какое поле в другой сущности владеет связью**.

- Обозначает, что текущая сторона связи — **не владелец** (inverse side)
- Помогает Hibernate понять, **не нужно создавать второй внешний ключ** или join-таблицу
- Синхронизирует двухсторонние связи

⚠️ Ошибки при неправильном `mappedBy`:

- Если обе стороны указаны без `mappedBy`, Hibernate создаст **двойную связь** или **join-таблицу**
- Если указать неправильное имя поля — **ошибка маппинга**

✅ Итого:

- `mappedBy` используется на **обратной стороне связи**
- Указывает Hibernate, **где реально управляется связь**
- Помогает избежать лишних FK или join-таблиц

```java
@Entity @Table(name="task")
class EmployeeTask {
   @Column(name="id")
   public Integer id;

   @Column(name="name")
   public String description;

//создается внешний ключ employee_id в таблице EmployeeTask
   @ManyToOne @JoinColumn(name = "employee_id")
   public Employee employee;

   @Column(name="deadline")
   public Date deadline;
}
```

Создается внешний ключа (foreign key)  `employee_id` в таблице `EmployeeTask`

### **параметр** optional

В Hibernate **optional параметр** обычно относится к параметру или ассоциации, которые могут быть `null` — то есть необязательными.

```java
@Entity
public class Employee {

    @ManyToOne(optional = true)  // optional = true означает, что связь может быть null
    @JoinColumn(name = "department_id")
    private Department department;

    // геттеры и сеттеры
}
```

- `optional = true` — связь необязательна, то есть поле может быть `null`.
- Если `optional = false`, то Hibernate будет ожидать, что связь всегда присутствует (не null).

Это влияет на SQL DDL (например, создаваемые внешние ключи будут с `nullable=true/false`) и на поведение Hibernate.

### Основные параметры `@Column`

| Параметр | Описание |
| --- | --- |
| `name` | Имя столбца в таблице БД (по умолчанию — как имя поля) |
| `nullable` | Разрешает ли `NULL` в БД (по умолчанию `true`) |
| `unique` | Уникальность значения |
| `length` | Длина поля (применимо к `String`; по умолчанию 255) |
| `precision` | Кол-во **значащих цифр** (для `BigDecimal`) |
| `scale` | Кол-во цифр **после запятой** (для `BigDecimal`) |
| `insertable` | Участвует ли поле в `INSERT` запросе (`true` по умолчанию) |
| `updatable` | Участвует ли поле в `UPDATE` запросе (`true` по умолчанию) |
| `columnDefinition` | Прямое SQL-описание столбца (например: `TEXT`, `DECIMAL(10,2)`) |
| `table` | Указывает имя таблицы (если отличается от основной `@Table`) |

**@Column(nullable = true/false)**

Для обычных колонок в таблице:

```java
@Column(nullable = true)
private String description;
```

- `nullable = true` — колонка в базе может принимать `null`.
- Это не совсем “optional параметр” в Java, но важно для Hibernate.

⚠️ Важно

- Если поле аннотировано `@Transient`, оно **не будет отображено** в БД, даже если есть `@Column`
- Если поле `nullable = false`, но в Java переменная `null` — при сохранении будет `ConstraintViolationException`

### @MapsId

```java
@Entity
public class Employee {
    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String name;
}

@Entity
public class EmployeeDetail {
    @Id
    private Long id;

    private String address;

    @OneToOne
    @MapsId  // Используем id из Employee
    @JoinColumn(name = "id")
    private Employee employee;
}

```

- В `EmployeeDetail` **нет отдельного PK** — столбец `id` одновременно **PK и FK** на `Employee`.
- `@MapsId` говорит Hibernate, что `EmployeeDetail.id = Employee.id`.
- При сохранении `EmployeeDetail` Hibernate автоматически возьмёт id из связанного `Employee`.

| Employee | EmployeeDetail |
| --- | --- |
| id (PK, auto-increment) | id (PK и FK на Employee) |
| name | address |

| Без `@MapsId` | С `@MapsId` |
| --- | --- |
| Своя колонка `id` с автоинкрементом | Колонка `id` совпадает с FK на `Employee` |
| Внешний ключ — отдельный столбец `employee_id` | Внешний ключ и PK — один и тот же столбец `id` |
| Возможна независимая жизнь `EmployeeDetail` | `EmployeeDetail` тесно связана с `Employee` |

### **Для чего нужна аннотация Access?**

Аннотация `@Access` в JPA (и Hibernate) указывает, **как именно JPA будет обращаться к полям сущности**:

- через **поля напрямую (`field`)**
- или через **геттеры/сеттеры (`property`)**

По умолчанию JPA определяет тип доступа по **месту первой аннотации `@Id`**:

| Где стоит `@Id`? | Тип доступа |
| --- | --- |
| На поле | `AccessType.FIELD` |
| На геттере | `AccessType.PROPERTY` |

🔁 Смешанный доступ — override для одного поля:

```java
@Entity
@Access(AccessType.FIELD)
public class Book {

    @Id
    private Long id;

    private String title;

    @Access(AccessType.PROPERTY)
    @Column(name = "book_price")
    public BigDecimal getPrice() {
        return ...;
    }
}
```

| Ситуация | Решение |
| --- | --- |
| Нужно использовать **инкапсуляцию** через геттеры | `@Access(AccessType.PROPERTY)` |
| Поля `private`, нет логики в методах | `@Access(AccessType.FIELD)` (по умолчанию) |
| Хочешь смешать стили доступа | `@Access` на поле или метод |

Пять причин использовать `AccessType.FIELD:` 

[https://thorben-janssen.com/access-strategies-in-jpa-and-hibernate/](https://thorben-janssen.com/access-strategies-in-jpa-and-hibernate/)

**Reason 5 to use** `AccessType.FIELD`**: Avoid bugs when working with proxies**
If you use property-based access, Hibernate initializes the attributes of the proxy object when you call the getter method. That’s always the case if you use the proxy object in your business code. But quite a lot of equals and hashCode implementations access the attributes directly. If this is the first time you access any of the proxy attributes, these attributes are still uninitialized.

### Составной ключ в hibernate

1. Использование `@EmbeddedId`
Создаёте отдельный класс, который будет содержать поля составного ключа и помечаете его аннотацией `@Embeddable`. В основной сущности используете это как поле с аннотацией `@EmbeddedId`.

```java
@Embeddable
public class OrderId implements Serializable {
    private Long orderId;
    private Long productId;

    // Конструкторы, equals, hashCode, геттеры/сеттеры
}

@Entity
public class Order {
    @EmbeddedId
    private OrderId id;

    private Integer quantity;

    // Конструкторы, геттеры/сеттеры
}
```

2. Использование `@IdClass`
Создаёте отдельный класс с ключевыми полями и используете его в сущности через `@IdClass`.

```java
public class OrderId implements Serializable {
    private Long orderId;
    private Long productId;

    // equals и hashCode
}

@Entity
@IdClass(OrderId.class)
public class Order {
    @Id
    private Long orderId;

    @Id
    private Long productId;

    private Integer quantity;

    // геттеры/сеттеры
}
```

Основные отличия:

- `@EmbeddedId` — составной ключ как объект в поле.
- `@IdClass` — ключевые поля объявлены непосредственно в сущности, а класс используется для описания составного ключа.

### Допустимые типы для первичного ключа

1. Примитивные типы и их обёртки
2. Строковые типы (String)
3. Типы дат 
- `java.util.Date`
- `java.time.LocalDate`
- `java.time.LocalDateTime`
1. Классы-обёртки (Composite keys)
- Классы, помеченные как `@Embeddable` (в случае составных ключей)
- Классы, использующиеся с `@IdClass`

Что нельзя использовать

- Коллекции (List, Set и т.д.)
- Сложные объекты без сериализации и аннотаций (`@Embeddable`)
- `float`, `double` (нежелательно из-за проблем с точностью)

### @JoinTable

Аннотация `@JoinTable` в JPA (Hibernate) используется для настройки промежуточной таблицы при **связях "многие ко многим" (`@ManyToMany`)** или **"один ко многим через объединяющую таблицу" (`@OneToMany` в некоторых случаях.**

```java
@Entity
public class Student {
    @Id
    private Long id;

    @ManyToMany
    @JoinTable(
        name = "student_course", // имя промежуточной таблицы
        joinColumns = @JoinColumn(name = "student_id"), // FK на текущую сущность
        inverseJoinColumns = @JoinColumn(name = "course_id") // FK на другую сущность
    )
    private Set<Course> courses = new HashSet<>();
}
```

### Аннотации @OrderBy и @OrderColum

✅`@OrderBy` — сортировка на уровне SQL (не сохраняется в БД)

- **Описание:** указывает на сортировку коллекции **на уровне запроса к БД**.
- **Порядок сортировки не сохраняется**, а извлекается каждый раз заново.
- Работает с `List`, `Set`, `Collection`.

✅ `@OrderColumn` — сохраняет порядок в БД

- **Описание:** сохраняет порядок элементов в отдельной колонке (обычно `order_index`).
- Применяется **только к `List`**, потому что `List` упорядочен.
- Позволяет сохранить порядок при добавлении, удалении и обновлении элементов.

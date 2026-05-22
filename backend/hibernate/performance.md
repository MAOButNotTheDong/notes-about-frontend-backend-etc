# Hibernate: производительность (Transient, кеш, блокировки, N+1, Criteria, Events, @GeneratedValue)

## Содержание

- [Кеширование данных](#кеширование-данных)
- [Стандартные типы блокировок JPA](#стандартные-типы-блокировок-jpa)
- [Проблема N+1 Select и пути ее решения](#проблема-n1-select-и-пути-ее-решения)
- [Criteria API](#criteria-api)
- [Events and Callbacks (триггеры)](#events-and-callbacks-триггеры)
- [`@GeneratedValue` , Sequence](#generatedvalue--sequence)

1. `transient` (ключевое слово Java)

```java
@Transient
private transient String tempData;
```

- Это **ключевое слово Java**, означает: поле **не сериализуется** и **не участвует в персистенции**
- Hibernate тоже игнорирует его

2. `@Transient` (аннотация JPA)

- Это аннотация **из `javax.persistence`**
- Говорит JPA/Hibernate: **не маппить поле в БД**

👉 Оба варианта делают одно и то же для Hibernate, но `@Transient` — **предпочтительнее**, потому что:

- Работает независимо от сериализации Java
- Явно отражает намерение для JPA
- Лучше читается и безопаснее (не влияет на сериализацию JSON и др.)

### **Кеширование данных**

[Кеширование данных в Hibernate (JavaRush)](https://javarush.com/quests/lectures/questhibernate.level14.lecture04)

Hibernate поддерживает три уровня кэширования:

- Кеширование на уровне сессии (Session)
- Кеширование на уровне SessionFactory
- Кеширование запросов (и их результатов)

![hibernate-cache-levels](../assets/hibernate-cache-levels.jpeg)

[Настройка кэша второго уровня (JavaRush)](https://javarush.com/quests/lectures/questhibernate.level14.lecture05)
📚 Типы стратегий кэширования (`CacheConcurrencyStrategy`):

| Стратегия | Описание |
| --- | --- |
| `READ_ONLY` | Только для неизменяемых данных |
| `NONSTRICT_READ_WRITE` | Допускает нестрогую согласованность (могут быть устаревшие данные) |
| `READ_WRITE` | Безопасный, с блокировкой версий (обычно рекомендуется) |
| `TRANSACTIONAL` | Только с JTA и поддержкой транзакционного кэша |

| Кэш-провайдер | Поддержка | Популярность |
| --- | --- | --- |
| Ehcache | ✅ Да | ⭐⭐⭐⭐⭐ |
| Infinispan | ✅ Да | ⭐⭐⭐⭐ |
| Caffeine | ✅ Да | ⭐⭐⭐⭐ |
| Redis (через JCache) | ✅ Да | ⭐⭐⭐ |

| Особенность | Кэш 1-го уровня | Кэш 2-го уровня |
| --- | --- | --- |
| Область действия | Только внутри `Session` | Между сессиями |
| Настройка | Автоматическая | Требует конфигурации |
| Где хранится | Память JVM | Память или внешнее хранилище |
| Сущности | ✅ Да | ✅ Да |
| Коллекции | ❌ Нет | ✅ Да |
- L2-кэш работает **только для `get()`/`find()`**, но **не кэширует HQL/JPQL запросы**, если не включён query cache.
- Кэш **всегда должен быть согласован с БД** — иначе риск устаревших данных.
- Не кэшируй данные, которые часто обновляются

| Особенность | Кэш 1-го уровня | Кэш 2-го уровня |
| --- | --- | --- |
| Область действия | Только внутри `Session` | Между сессиями |
| Настройка | Автоматическая | Требует конфигурации |
| Где хранится | Память JVM | Память или внешнее хранилище |
| Сущности | ✅ Да | ✅ Да |
| Коллекции | ❌ Нет | ✅ Да |

### Стандартные типы блокировок JPA

| LockModeType | Описание |
| --- | --- |
| `NONE` | Без блокировки. Просто загружается сущность. |
| `OPTIMISTIC` | Оптимистичная блокировка: проверяет версию при обновлении. |
| `OPTIMISTIC_FORCE_INCREMENT` | Увеличивает версию сразу — даже без изменений. |
| `PESSIMISTIC_READ` | Пессимистичная блокировка: **`SELECT ... FOR SHARE`** или аналог. |
| `PESSIMISTIC_WRITE` | Пессимистичная блокировка: **`SELECT ... FOR UPDATE`**. |
| `PESSIMISTIC_FORCE_INCREMENT` | То же, что `PESSIMISTIC_WRITE`, но также **увеличивает версию**. |
| `READ` *(устаревшее значение)* | Синоним `OPTIMISTIC`. |
| `WRITE` *(устаревшее значение)* | Синоним `OPTIMISTIC_FORCE_INCREMENT`. |

`OPTIMISTIC` and `OPTIMISTIC_FORCE_INCREMENT`

| Поведение | `OPTIMISTIC` | `OPTIMISTIC_FORCE_INCREMENT` |
| --- | --- | --- |
| Изменяется версия при `lock()` | ❌ Нет | ✅ Да |
| Может быть "перебит" другой транзакцией | ✅ Да | ✅ Да (если позже, как в твоем примере) |
| Повышенная вероятность `OptimisticLockException` | ❌ Ниже | ✅ Выше (что и нужно в некоторых случаях) |
| Назначение | "Разреши мне изменить, если никто не помешал" | "Я **точно собираюсь менять**, даже если не сейчас" |

| Время | Транзакция | Действие | Версия |
| --- | --- | --- | --- |
| T1 | A | Загружает объект с версией = 1 | 1 |
| T2 | A | `lock(obj, OPTIMISTIC_FORCE_INCREMENT)` | → версия = 2 |
| T3 | B (параллельно) | Загружает объект (уже версия = 2) | 2 |
| T4 | B | `lock(obj, OPTIMISTIC_FORCE_INCREMENT)` | → версия = 3 |
| T5 | A | Изменяет объект и делает `flush()` | ❌ **Версия в A — 1**, а в БД уже **3** → `OptimisticLockException` |

| LockMode | SQL (в PostgreSQL) |
| --- | --- |
| `PESSIMISTIC_READ` | `SELECT ... FOR SHARE` (или аналог в СУБД) |
| `PESSIMISTIC_WRITE` | `SELECT ... FOR UPDATE` |
| `PESSIMISTIC_FORCE_INCREMENT` | `SELECT ... FOR UPDATE`, потом `UPDATE` версии |

### Проблема N+1 Select и пути ее решения

1. JOIN FETCH

```sql
SELECT d FROM Department d JOIN FETCH d.employees
```

→ Hibernate сделает **один запрос с `JOIN`**, загрузит всё сразу.

1. @BatchSize

```sql
@Entity
@BatchSize(size = 10)
public class Department { ... }
```

→ Вместо N запросов будет ≈ N / 10 запросов.

Также работает для `@OneToMany`, `@ManyToOne`, `@ElementCollection`.

1. `EntityGraph` (JPA 2.1+)

```java
EntityGraph<Department> graph = em.createEntityGraph(Department.class);
graph.addSubgraph("employees");

TypedQuery<Department> query = em.createQuery("FROM Department", Department.class);
query.setHint("javax.persistence.fetchgraph", graph);
```

1. `FetchType.EAGER`

### Criteria API

**Criteria API** — это способ **программно** (на Java-коде) создавать **типобезопасные SQL-подобные запросы**, без использования строк (как в JPQL или HQL). Он особенно полезен, когда запрос строится динамически — например, с разными условиями фильтрации.

| Преимущество | Описание |
| --- | --- |
| 🧠 Типобезопасность | Компилятор проверит правильность полей, классов и типов |
| 🔄 Динамичность | Можно добавлять WHERE/ORDER BY условия на лету |
| 🧱 Интеграция с JPA | Работает с `EntityManager` |
| 🚫 Безопасность | Нет риска SQL-инъекций, как при использовании строк |

Альтернативы

- **JPQL / HQL** — строковые запросы, читаемые, но не типобезопасные
- **QueryDSL** — более мощный и читаемый DSL для построения запросов
- **Spring Data Specifications** — расширение Criteria API с шаблонами

### Events and Callbacks (триггеры)

| Аннотация | Когда вызывается |
| --- | --- |
| `@PrePersist` | перед вставкой в БД (`INSERT`) |
| `@PostPersist` | сразу после вставки |
| `@PreUpdate` | перед обновлением (`UPDATE`) |
| `@PostUpdate` | сразу после обновления |
| `@PreRemove` | перед удалением (`DELETE`) |
| `@PostRemove` | сразу после удаления |
| `@PostLoad` | после загрузки объекта из БД |

| Цель | Лучше использовать |
| --- | --- |
| Запись `created_at`, `updated_at` | `@PrePersist`, `@PreUpdate` |
| Аудит (все сущности) | `Interceptor`, `EventListener` |
| Валидация перед сохранением | `@PrePersist` / `@PreUpdate` |
| Обновление связанных сущностей | EntityListener или Interceptor |
| Системная логика (вне Java) | Триггеры СУБД |

### `@GeneratedValue` , Sequence

[https://habr.com/ru/companies/haulmont/articles/653843/](https://habr.com/ru/companies/haulmont/articles/653843/)

- `@GeneratedValue` — говорит Hibernate, что значение ключа должно генерироваться автоматически.
- `strategy` — стратегия генерации. Возможные значения:
    - `AUTO` — Hibernate сам выбирает стратегию на основе используемой базы данных.
    - `IDENTITY` — база данных автоматически генерирует уникальное значение (обычно автоинкремент).
    - `SEQUENCE` — используется последовательность (подходит для PostgreSQL, Oracle и др.).
    - `TABLE` — используется отдельная таблица для хранения текущего значения (менее эффективно)

Что делает `allocationSize`

Hibernate:

- запрашивает **один раз** `nextval` у sequence
- резервирует **allocationSize** ID в памяти
- при следующей порции — опять обращается к sequence

| Сценарий | Рекомендуемое значение |
| --- | --- |
| 🧪 Тестирование, отладка | `1` |
| 🚀 Продакшн, высокая нагрузка | `20–100` и больше |
| 💡 Частая вставка большого количества данных | `100–1000` |

Минусы слишком маленького значения

- `allocationSize = 1` → каждый `persist()` делает `SELECT nextval` → медленно
- Потеря производительности на каждом insert

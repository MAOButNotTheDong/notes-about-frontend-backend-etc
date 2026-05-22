# `Transactional`

## Содержание

- [Что делает `@Transactional`](#что-делает-transactional)
- [Transaction propagations](#transaction-propagations)

[Spring Transaction Management: @Transactional In-Depth](https://www.marcobehler.com/guides/spring-transaction-management-transactional-in-depth)

### Что делает `@Transactional`

- **Открывает транзакцию** перед вызовом метода
- Выполняет метод
- Если:
    - метод завершился успешно — **коммит**
    - произошло исключение — **роллбэк** (по умолчанию только для unchecked exceptions)

```java
@Transactional(
    propagation = Propagation.REQUIRED,
    isolation = Isolation.READ_COMMITTED,
    rollbackFor = {CustomException.class},
    timeout = 30,
    readOnly = false
)
```

- `propagation` — как транзакция ведёт себя при вложенных вызовах
- `isolation` — уровень изоляции для предотвращения проблем при параллельных запросах
- `rollbackFor` — для каких исключений делать откат
- `timeout` — макс. время выполнения транзакции
- `readOnly` — оптимизация, если транзакция только читает данные

Важные детали

1. **Работает только с Spring-managed bean'ами**

`@Transactional` должен быть на бине, который Spring создаёт (через `@Component`, `@Service`, и т.д.)

1. **Не работает внутри одного bean'а**

Eсли ты вызываешь `this.method()` внутри  того же класса (настоящего класса, а не прокси), прокси не сработает

1. **По умолчанию — rollback только для `RuntimeException`**

### Transaction propagations

**`Propagation`** определяет, что должно происходить, если **вызванный метод уже исполняется внутри транзакции**:

- Продолжать использовать текущую транзакцию?
- Создать новую?
- Прервать выполнение, если транзакция уже есть?

| Тип | Описание |
| --- | --- |
| `REQUIRED` (по умолчанию) | Использует текущую транзакцию, если она есть, иначе создаёт новую |
| `REQUIRES_NEW` | Всегда создаёт **новую транзакцию**, приостанавливая текущую |
| `SUPPORTS` | Использует текущую транзакцию, если она есть; иначе — без транзакции |
| `NOT_SUPPORTED` | Всегда **без транзакции**, приостанавливает текущую |
| `MANDATORY` | Требует уже открытую транзакцию, иначе — `IllegalTransactionStateException` |
| `NEVER` | Работает **только вне транзакции**, иначе выбрасывает исключение |
| `NESTED` | Создаёт вложенную транзакцию (если поддерживается `DataSource`) — работает через savepoints |

Вложенные транзакции (`NESTED`) создают **savepoint** — точку, к которой можно откатиться **без полного rollback внешней транзакции**.

- `NESTED` требует, чтобы **DataSource поддерживал Savepoints**, иначе оно ведёт себя как `REQUIRED`.
- Работает, например, с **DataSourceTransactionManager** (`JdbcTemplate`, H2, PostgreSQL и др).

Про `REQUIRES_NEW` и `REQUIRED` 1:14:55

[https://youtu.be/rKRm3h0V8Lo?si=J_IQD30oJfLqOsiq&t=4495](https://youtu.be/rKRm3h0V8Lo?si=J_IQD30oJfLqOsiq&t=4495)

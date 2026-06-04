# Конспекты

## 🎨 Frontend

### Общее

- [Форматы изображений](frontend/common.md)

### HTML

- [HTML / WEB API](frontend/html.md)

### CSS

- [Replaced elements](frontend/css/replaced.md)
- [Разное (специфичность, display)](frontend/css/basics.md)
- [Flex](frontend/css/flex.md)
- [Grid](frontend/css/grid.md)
- [Background](frontend/css/background.md)
- [Position (fixed, sticky)](frontend/css/position.md)
- [Контекст наложения (stacking context)](frontend/css/stacking.md)

### JavaScript

- [Основы (npm, let/var, TDZ, strict, типы, операторы, импорты и др.)](frontend/js/basics.md)
- [Function (замыкание)](frontend/js/function.md)
- [ООП (this, классы, прототипы, дескрипторы, итерация)](frontend/js/oop.md)
- [DOM](frontend/js/dom.md)
- [Promise](frontend/js/promise.md)
- [Подключение скриптов и модулей](frontend/js/modules.md)

### TypeScript

- [Литеральные типы и `as const`](frontend/ts/literals.md)
- [Enum vs `as const`](frontend/ts/enum.md)
- [`void`](frontend/ts/void.md)
- [`any` vs `unknown`](frontend/ts/any-unknown.md)
- [tsconfig.json (target, lib, declaration, sourceMap)](frontend/ts/tsconfig.md)

### React

- [Что такое React](frontend/react/intro.md)
- [Рефы и DOM, перенаправление рефов](frontend/react/refs.md)
- [Хуки (useMemo, useEffect, useCallback, useDeferredValue)](frontend/react/hooks.md)

## ⚙️ Backend

### Java

- [Основы (HashCode, обёртки, авто-боксинг, методы, Scanner, Generics)](backend/java/basics.md)
- [Collection (структура, fail-fast/fail-safe, Comparator/Comparable, immutable/unmodifiable)](backend/java/collection.md)
- [Web (сервлеты, жизненный цикл, REST)](backend/java/web.md)
- [HTTP (структура запроса, методы, статусы, headers, keep-alive, content-type)](backend/java/http.md)
- [ООП (принципы, функц. интерфейсы, лямбды, ссылки, модификаторы, GC, Stream, дата/время и др.)](backend/java/oop.md)
- [Многопоточность (Thread, Executor, синхронизация, ThreadLocal, deadlock, concurrent коллекции)](backend/java/concurrency.md)
- [Паттерны (Observer, Decorator, Factory, Command, Adapter, Facade, Template, Composite, State)](backend/java/patterns.md)
- [Остальные вопросы](backend/java/other.md)

### Spring

- [Core (контекст, бины, DI, scope, BeanFactory, события, AOP)](backend/spring/core.md)
- [`@Transactional` и propagation](backend/spring/transactional.md)
- [Web (сервлеты, MVC, REST, ControllerAdvice, Feign/RestTemplate, Interceptor)](backend/spring/web.md)
- [Cloud](backend/spring/cloud.md)
- [Spring Security (authenticationManager, JWT, OAuth)](backend/spring/security.md)

### SQL / БД

- [Основы (CAP, DDL/DML/TCL/DCL, joins, WHERE/HAVING/ORDER, EXISTS/IN/MERGE, constraint, ключи, индексы)](backend/hibernate/sql-basics.md)
- [Процедуры и транзакции (процедуры, триггеры, врем. таблицы, транзакции, блокировки, уровни изоляции)](backend/hibernate/sql-procedures-transactions.md)
- [Нормализация](backend/hibernate/sql-normalization.md)

### Hibernate / JPA

- [Жизненный цикл сущности (статусы, persist/save, cascade, get/load)](backend/hibernate/lifecycle.md)
- [Маппинг и наследование (@Embeddable, стратегии, @MappedSuperclass, @Enumerated, @ElementCollection)](backend/hibernate/mapping.md)
- [Связи и ключи (типы связей, mappedBy, @Column, @MapsId, @Access, составной ключ, @JoinTable, @OrderBy)](backend/hibernate/relations.md)
- [Производительность (Transient, кеш, блокировки, N+1, Criteria, Events, @GeneratedValue)](backend/hibernate/performance.md)

## 🚢 DevOps

### Linux

- [Команды, навигация, процессы, история](devops/linux.md)

### Kubernetes

- [Команды (Docker, Pods, Deployment, Services)](devops/kubernetes/commands.md)
- [Архитектура (Worker Node, Labels, ReplicaSets, Deployments, DaemonSets)](devops/kubernetes/architecture.md)

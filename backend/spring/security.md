# Spring Security

## Содержание

- [Надо ли создавать Bean authenticationManager?](#надо-ли-создавать-bean-authenticationmanager)
- [JWT token](#jwt-token)

### Надо ли создавать Bean authenticationManager?

В Spring Security 5 и выше (особенно в Spring Boot 2.7+ и 3.x) с использованием **нового способа конфигурации безопасности на основе `SecurityFilterChain`** — **обычно `AuthenticationManager` создаётся автоматически** из настроек.

Когда создавать `AuthenticationManager` как Bean вручную?

- Если тебе нужно **внедрить и использовать `AuthenticationManager` напрямую** в коде (например, в сервисах, для ручной аутентификации).
- Если ты хочешь **кастомизировать логику аутентификации** (например, добавить свои провайдеры аутентификации).
- Если используешь устаревший стиль с `WebSecurityConfigurerAdapter` (до Spring Security 5.7).

| Ситуация | Нужно ли создавать бин AuthenticationManager? |
| --- | --- |
| Используешь новый стиль с `SecurityFilterChain` | Обычно **нет** |
| Нужно явно внедрить AuthenticationManager | **Да**, через `AuthenticationConfiguration` |
| Старый стиль с `WebSecurityConfigurerAdapter` | Создавали раньше в `configure(AuthenticationManagerBuilder)` |

### JWT token

https://habr.com/ru/articles/340146/

```java
<Header>.<Payload>.<Signature>
const token = encodeBase64Url(header) + '.' + encodeBase64Url(payload) + '.' + encodeBase64Url(signature)
// JWT Token
/*
eyJ0eXAiOiJKV1QiLCJhbGciOiJIUzI1NiJ9. //header
eyJ1c2VySWQiOiJiMDhmODZhZi0zNWRhLTQ4ZjItOGZhYi1jZWYzOTA0NjYwYmQifQ. //payload
-xN_h82PHVTCMA9vdoHrcZxH-x5mb11y1537t3rGzcM //signature
*/
```

1. Header (заголовок)

Обычно содержит тип токена и алгоритм подписи.

Закодировано в Base64URL → первая часть токена.

```jsx
{
  "alg": "HS256",
  "typ": "JWT"
}
```

1. Payload (полезная нагрузка)
Содержит **заявления (claims)** — данные о пользователе и дополнительную информацию.

```jsx
{
  "sub": "1234567890",
  "name": "Jon Doe",
  "iat": 1516239022
}
```

- *iss* (issuer) — определяет приложение, из которого отправляется токен.
- *sub* (subject) — определяет тему токена.
- *exp* (expiration time) — время жизни токена.

⚠️ Эти данные **не зашифрованы**, только **закодированы** — не передавайте чувствительную информацию!

1. Signature (подпись)

Используется для проверки подлинности токена.

Пример для алгоритма HS256:

```jsx
HMACSHA256(
  base64UrlEncode(header) + "." + base64UrlEncode(payload),
  secret
)
```

```jsx
HEADER:   {"alg": "HS256", "typ": "JWT"}
PAYLOAD:  {"sub": "1234567890", "name": "Jon Doe", "iat": 1516239022}
SECRET:   your-256-bit-secret

JWT:
eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.
eyJzdWIiOiIxMjM0NTY3ODkwIiwibmFtZSI6IkpvbiBEb2UiLCJpYXQiOjE1MTYyMzkwMjJ9.
SflKxwRJSMeKKF2QT4fwpMeJf36POk6yJV_adQssw5c

```

OAuth 2.0

**OAuth 2.0** — это протокол авторизации, который позволяет приложениям получать ограниченный доступ к учетной записи пользователя на другом сервисе без передачи пароля. Это стандарт безопасности, широко используемый в интернете.

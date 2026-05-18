# Остальные вопросы

1. Вопрос. А как часто надо закрывать сессию в hibernate? В документации сказано, что:

    Более того, контекст персистентности содержит жесткие ссылки на все свои объекты, предотвращая их сборку мусора. Таким образом, сеанс должен быть отменен после завершения единицы работы.

    Furthermore, a persistence context holds a hard references to all its entities, preventing them from being garbage collected. Thus, the session must be discarded once a unit of work is complete.

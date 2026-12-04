# Розділ 2. Проєктування архітектури

## 2.1 Контекст і контейнери

```mermaid
C4Context
Person(student, "Студент", "Публікація, пошук та участь")
System(app, "Платформа студентських ІТ-проєктів", "Добір команди та виконання завдань")
Rel(student, app, "Працює через браузер", "HTTPS")
```

```mermaid
C4Container
Person(student, "Студент")
System_Boundary(platform, "Платформа") {
  Container(spa, "Вебклієнт", "React, TypeScript")
  Container(api, "Сервер", "Node.js, Express, TypeScript")
  ContainerDb(db, "База даних", "PostgreSQL")
}
Rel(student, spa, "Використовує", "HTTPS")
Rel(spa, api, "Викликає API", "REST/JSON")
Rel(api, db, "Читає та змінює дані", "SQL")
```

## 2.2 Компоненти серверного ядра

```mermaid
C4Component
Container(spa, "Вебклієнт", "React")
ContainerDb(db, "База даних", "PostgreSQL")
Container_Boundary(api, "Сервер Express") {
  Component(auth, "Ідентифікація і доступ", "Middleware")
  Component(catalog, "Профілі та каталог", "Модуль")
  Component(recruit, "Набір та членства", "Модуль")
  Component(tasks, "Дошка завдань", "Модуль")
}
Rel(spa, auth, "Надсилає запит", "HTTPS")
Rel(auth, catalog, "Передає контекст користувача")
Rel(auth, recruit, "Передає контекст користувача")
Rel(auth, tasks, "Передає контекст користувача")
Rel(catalog, db, "Читає та зберігає")
Rel(recruit, db, "Серіалізує схвалення")
Rel(tasks, db, "Перевіряє членство і зберігає")
```

Модуль набору реалізує SRS-FUN-05–08 і SRS-FUN-14. Дошка реалізує SRS-FUN-09–12. Обмеження доступу застосовуються для кожного приватного ресурсу. Повні вимоги наведено у [SRS](srs.md).

## 2.3 Архітектурне рішення

[ADR-001. Модульний моноліт і PostgreSQL](adr/0001-modular-monolith-postgresql.md)

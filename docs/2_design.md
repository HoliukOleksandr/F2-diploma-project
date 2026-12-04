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

## 2.4 Реляційна модель

```mermaid
erDiagram
    USER ||--o{ PROJECT : owns
    USER ||--o{ APPLICATION : submits
    USER ||--o{ MEMBERSHIP : joins
    USER ||--o{ USER_SKILL : lists
    SKILL ||--o{ USER_SKILL : describes
    PROJECT ||--o{ PROJECT_ROLE : defines
    PROJECT ||--o{ TASK : contains
    PROJECT_ROLE ||--o{ APPLICATION : receives
    PROJECT_ROLE ||--o{ MEMBERSHIP : allocates
    MEMBERSHIP o|--o{ TASK : handles
    USER { uuid id PK
      string email UK
      string password_hash }
    SKILL { uuid id PK
      string name UK }
    USER_SKILL { uuid user_id PK, FK
      uuid skill_id PK, FK }
    PROJECT { uuid id PK
      uuid owner_id FK
      string title
      string state }
    PROJECT_ROLE { uuid id PK
      uuid project_id FK
      string name
      int capacity }
    APPLICATION { uuid id PK
      uuid role_id FK
      uuid user_id FK
      string status }
    MEMBERSHIP { uuid id PK
      uuid user_id FK
      uuid role_id FK
      string state }
    TASK { uuid id PK
      uuid project_id FK
      uuid assignee_membership_id FK
      string title
      string status }
```

Сервер і міграції перевіряють належність ролі, заявки, завдання й призначення конкретному проєкту. Часткові унікальні індекси забезпечують одну активну заявку та одне активне членство на кандидата у проєкті. Для унікальності в таблицях заявок і членств слід матеріалізувати project_id та зв'язати його з role_id складеним зовнішнім ключем. Власник, якого призначено на завдання, має окреме членство власника з роллю, що не враховується в наборі.

## 2.5 Контракт REST API

[OpenAPI 3.0](api/openapi.yaml). Контракт описує заявки, членства та дошку за SRS-FUN-05–14. API повертає уніфікований об’єкт помилки.

## 2.6 Алгоритми критичних вузлів

### Схвалення заявки

```mermaid
flowchart TD
    A([Початок]) --> B[Почати транзакцію]
    B --> C[Заблокувати проєкт, роль і заявку в заданому порядку]
    C --> D{Власник, pending, відкритий проєкт і вільне місце?}
    D -- Так --> E[Створити членство і змінити заявку на approved]
    E --> F[Підтвердити транзакцію]
    D -- Ні --> G[Відкотити транзакцію й повернути причину]
    F --> H([Кінець])
    G --> H
```

### Призначення завдання

```mermaid
flowchart TD
    A([Початок]) --> B[Почати транзакцію і заблокувати проєкт]
    B --> C{Власник і проєкт відкритий?}
    C -- Так --> D{Завдання та активне членство з цього проєкту?}
    D -- Так --> E[Зберегти призначення і підтвердити транзакцію]
    C -- Ні --> F[Відкотити зміни й повернути помилку]
    D -- Ні --> F
    E --> G([Кінець])
    F --> G
```

### Вихід із команди

```mermaid
flowchart TD
    A([Початок]) --> B[Почати транзакцію і заблокувати проєкт, роль та членство]
    B --> C{Чинне власне членство?}
    C -- Так --> D[Закрити членство та зняти призначення]
    D --> E[Підтвердити транзакцію]
    C -- Ні --> F[Відкотити транзакцію]
    E --> G([Кінець])
    F --> G
```

Усі операції, що змінюють членство, стани набору та призначення, блокують проєкт перед підлеглими рядками. Це задає єдиний порядок для схвалення, виходу, призначення й архівування.

## 2.7 Інтеграційний аудит

| Вимога | API | Дані | Перевірка |
| --- | --- | --- | --- |
| SRS-FUN-07 | resolveApplication | application, project_role, membership | Два запити на останнє місце |
| SRS-FUN-11 | assignTask | task, membership | Відхилення чужого або неактивного членства |
| SRS-FUN-14 | leave | membership, task | Доступ закрито, призначення знято |

Аудит специфікацій зіставляє ідентифікатори, стани та кардинальності. Результати виконання тестів фіксуються після реалізації.

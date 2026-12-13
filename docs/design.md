# Как работает запись через страховую

## Контекст системы · C4, уровень 1

В границах задачи платформа HealthFlow, которая оркестрирует статусы между пациентом, клиникой и страховой. Клиника владеет удержанием слота, страховая проверкой покрытия. Для показа обе внешние системы можно заменить заглушками.

```mermaid
flowchart TD
    Patient([Пациент])
    Influencer([Влиятельный стейкхолдер])
    Support([Служба поддержки])

    subgraph HealthFlow System [HealthFlow]
        HF[Платформа записи и маршрутизации статусов]
    end

    Clinic[Клиника МИС]
    Insurance[Страховая]
    Notif[Сервис уведомлений]

    Patient -- "Выбор слота, полис" --> HF
    HF -- "Единый статус" --> Patient
    HF -- "CreateHold / CancelHold (sync)" --> Clinic
    Clinic -- "Статус слота" --> HF
    HF -- "CheckCoverage (async)" --> Insurance
    Insurance -- "CoverageResult" --> HF
    HF -- "Триггер" --> Notif
    Notif -- "Push / Email" --> Patient
    Influencer -. "Запрос доступа (ограничен)" .-> HF
    Support -. "Просмотр статуса (маскировано)" .-> HF
```

## Контейнеры · C4, уровень 2

Выбран вариант А . Единая точка правды для пациента — один статус, проще управлять согласиями и аудитом в одном месте. Минус — высокая связанность, управляем через TTL и fallback.

```mermaid
flowchart LR
    subgraph HealthFlow [HealthFlow]
        API[API Gateway & Orchestrator]
        DB[(HealthFlow DB)]
        Audit[(Audit Log)]
    end
    Patient([Пациент]) -->|REST| API
    API -->|Sync: CreateHold| Clinic[Клиника МИС]
    API -->|Async: CheckCoverage| Insurance[Страховая]
    Insurance -.->|Callback: CoverageResult| API
    API -->|Sync: ConfirmBooking| Clinic
    API <--> DB
    API -->|Write| Audit
```

## Что происходит после выбора слота

```mermaid
sequenceDiagram
    autonumber
    actor P as Пациент
    participant HF as HealthFlow
    participant C as Клиника
    participant I as Страховая
    participant N as Notification

    P->>HF: Выбор слота (doctor_id, slot_id)
    HF->>HF: Проверка Consent.insurance_sharing
    
    alt Согласие не активно
        HF-->>P: Экран запроса согласия
    else Согласие активно
        HF->>C: CreateHold(slot_id, patient_id, ttl=15m)
        C-->>HF: HoldResponse(hold_id, expires_at)
        HF->>I: CheckCoverage(policy, service_code, consent_id)
        
        alt APPROVED
            I-->>HF: CoverageResult(APPROVED, guarantee_id)
            HF->>C: ConfirmBooking(hold_id, guarantee_id)
            C-->>HF: BookingConfirmed
            HF->>N: SendNotification(«Подтверждено»)
            N-->>P: Push / Email
        else MANUAL_REVIEW
            I-->>HF: CoverageResult(MANUAL_REVIEW)
            HF-->>P: Статус «Проверка в страховой»
        else REJECTED
            I-->>HF: CoverageResult(REJECTED, reason)
            HF->>C: CancelHold(hold_id)
            HF->>N: SendNotification(«Отклонено», reason)
            N-->>P: Push / Email
        else Нет ответа за TTL
            HF-->>P: Статус «Время вышло. Страховая ещё проверяет»
        end
    end
```

**Данные карточки:** номер записи (`APT-1001`), пациент, врач, клиника, услуга, полис, статус, таймер холда. Если страховая явно ответила «нет покрытия», закрываем заявку и показываем «Отклонено» с кнопкой «Выбрать другой слот».

### Состояния записи

```mermaid
stateDiagram-v2
    [*] --> Hold : Пациент выбрал слот
    Hold --> CoverageCheck : Отправлен CheckCoverage
    CoverageCheck --> Confirmed : APPROVED
    CoverageCheck --> ManualReview : MANUAL_REVIEW
    CoverageCheck --> Rejected : REJECTED
    CoverageCheck --> Expired : TTL истек
    ManualReview --> Confirmed : Страховая одобрила
    ManualReview --> Rejected : Страховая отказала
    Confirmed --> [*]
    Rejected --> [*]
    Expired --> [*]
```

## Модель данных (ERD)

```mermaid
erDiagram
    PATIENT ||--o{ CONSENT : дает
    PATIENT ||--o{ APPOINTMENT : записывается
    PATIENT ||--o{ AUDIT_LOG : субъект
    APPOINTMENT ||--o| COVERAGE_REQUEST : требует
    COVERAGE_REQUEST ||--o| GUARANTEE_LETTER : имеет

    PATIENT {
        uuid id PK
        string full_name
        string phone
        string email
    }
    CONSENT {
        uuid id PK
        uuid patient_id FK
        string type
        string status
        timestamp valid_until
    }
    APPOINTMENT {
        uuid id PK
        uuid patient_id FK
        string doctor_id
        string clinic_id
        string slot_id
        timestamp slot_time
        string status
        timestamp hold_expires_at
    }
    COVERAGE_REQUEST {
        uuid id PK
        uuid appointment_id FK
        string policy_number
        string service_code
        string status
        string guarantee_id FK
        timestamp created_at
    }
    GUARANTEE_LETTER {
        uuid id PK
        uuid coverage_request_id FK
        string document_url
        timestamp issued_at
    }
    AUDIT_LOG {
        uuid id PK
        uuid actor_id
        string actor_role
        uuid patient_id FK
        string action
        string data_category
        timestamp accessed_at
        string result
    }
```

## Ответы на вопросы разработчика

### Какие данные создаём, читаем, меняем?
| Сущность | Создаём | Читаем | Меняем |
|----------|---------|--------|--------|
| Consent | При выдаче | При каждой проверке | При отзыве |
| Appointment | При выборе слота | При отображении | Статус |
| CoverageRequest | При отправке | При получении ответа | Статус |
| GuaranteeLetter | При approval | Для подтверждения | — |
| AuditLog | При каждом доступе | Для аудита | — |

### Интеграции и fallback
| Интеграция | Тип | Fallback |
|------------|-----|----------|
| HealthFlow - Клиника (`CreateHold`) | sync API | Ошибка - другое время |
| HealthFlow - Клиника (`GET /clinic/settings`) | sync, кеш 24 ч | Дефолт 15 мин + лог |
| HealthFlow - Страховая (`CheckCoverage`) | async queue | Нет ответа за TTL - «Время вышло», заявка остаётся |
| Страховая - HealthFlow (`CoverageResult`) | callback | Потерян - поллинг по `request_id` |
| HealthFlow - Клиника (`ConfirmBooking`) | sync API | 1 ретрай - ручная обработка |
| HealthFlow - Пациент | push - email - статус в приложении | Каскад |

### Что при ручной проверке?
`CoverageRequest.status = manual_review`. Анна видит «Проверка в страховой» + ожидаемое время. От неё ничего не требуется. Оператор видит полис, код услуги, стоимость, направление. Без медкарты. TTL истёк → слот освобождён, заявка осталась. Анна получает push после ответа страховой.

### Согласия и audit log
`insurance_sharing` и `service_notifications` — раздельно. Отзыв `insurance_sharing` блокирует новые `CheckCoverage`. `AuditLog` — при каждом доступе, включая поддержку и стейкхолдера.

### Что видит стейкхолдер?
Агрегаты и маскированные поля. Не видит: диагнозы, медкарту, историю, чужие персональные данные. Проверка: роль - цель - основание - объём - согласие. Хоть одно не выполнено - `denied` в `AuditLog`.

## Запуск и эксплуатация

| Решение | Как воспроизвести на показе |
| --- | --- |
| Где запустить | Один ноутбук, браузер и локальное приложение. Стенд нужен на время демонстрации. Сохранить записи, согласия и журнал в SQLite, чтобы после перезапуска подтвержденная запись не сбросилась. |
| На какую нагрузку рассчитываем | Для первых показов допускаем 10 человек. По 3 действия за минуту на человека — около 30 запросов в минуту, в среднем 0,5 рпс. Начинаем с одного процесса приложения и одного файла БД. |
| Кто входит | Три готовых демо-аккаунта: Анна (пациент), Оператор (поддержка), Стейкхолдер. Анна видит только свои записи и согласия. Поддержка видит статусы и журнал, но не может инициировать проверку покрытия. Стейкхолдер видит только агрегаты (статус покрытия, код услуги). Сервер проверяет роль и владельца при каждом действии. |
| Как показать сбой | У имитации страховой два режима: «работает» и «таймаут». При каждом таймауте записать время, номер записи и причину. После 3 таймаутов за последние 5 минут поддержка видит предупреждение «Страховая недоступна». Когда в окне останется меньше 3, предупреждение гаснет. |
| Как проверить время | В деморежиме можно выставить серверное время. Так проверяются последняя доступная секунда (14:59:59) и истечение срока (15:00:00) без реального ожидания. |
| Как проверить согласия | В деморежиме есть кнопка «Отозвать согласие». После нажатия новые запросы к страховой блокируются, а в журнале появляется запись `result = denied`. |

[Сценарий пациента](task.md) · [Приёмка](acceptance.md)

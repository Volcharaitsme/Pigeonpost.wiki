# 🏗️ Архитектура PigeonPost

## 📐 Общая схема системы

```mermaid
graph TD
    A[👤 Клиент] -->|HTTP REST| B[🌐 FastAPI Gateway]
    B --> C[🕊️ Pigeon Service]
    B --> D[📦 Parcel Service]
    B --> E[🗺️ Route Service]
    C --> F[(🗄️ SQLite DB)]
    D --> F
    E --> F
    C -->|Push| G[ Alert Service]
    G -->|Telegram Bot| H[📱 Хозяин голубя]
    
    style A fill:#f9f,stroke:#333,stroke-width:2px,color:#000
    style B fill:#bbf,stroke:#333,stroke-width:2px,color:#000
    style C fill:#333,stroke:#aaa,stroke-width:1px,color:#fff
    style D fill:#333,stroke:#aaa,stroke-width:1px,color:#fff
    style E fill:#333,stroke:#aaa,stroke-width:1px,color:#fff
    style F fill:#bfb,stroke:#333,stroke-width:2px,color:#000
    style G fill:#fbb,stroke:#333,stroke-width:2px,color:#000
    style H fill:#333,stroke:#aaa,stroke-width:1px,color:#fff
```

## 🧩 Модули системы

```mermaid
graph LR
    subgraph "Backend (Python/FastAPI)"
        M1[models.py] --> M2[crud.py]
        M2 --> M3[routes.py]
        M3 --> M4[main.py]
    end
    
    subgraph "Data Layer"
        M1 --> DB[(SQLite)]
    end
    
    subgraph "Tests"
        T1[test_pigeons.py]
        T2[test_parcels.py]
    end
    
    T1 --> M2
    T2 --> M2
```

## 🔄 State Machine голубя

```mermaid
stateDiagram-v2
    [*] --> Отдыхает
    Отдыхает --> Летит: назначен маршрут
    Летит --> Ест_семки: нашёл крышу
    Ест_семки --> Летит: доехал
    Летит --> Заблудился: плохая погода
    Заблудился --> Летит: нашёл ориентир
    Заблудился --> Сбит_тапком: неудача
    Летит --> Доставил: прибыл
    Доставил --> Отдыхает: вернулся домой
    Сбит_тапком --> [*]: R.I.P. 🪦
```

## 📈 Sequence Diagram: процесс доставки

```mermaid
sequenceDiagram
    participant U as 👤 Пользователь
    participant API as 🌐 API
    participant P as 🕊️ Голубь
    participant D as 📦 Посылка
    
    U->>API: POST /parcels
    API->>P: Назначить свободного голубя
    P-->>API: "Я Геннадий, полетел"
    API-->>U: 200 OK, голубь назначен
    
    loop Каждые 5 минут
        P->>API: PATCH /pigeons/{id}/status
        API-->>U: Push: "Голубь ест семки на крыше"
    end
    
    P->>D: Доставил посылку
    P->>API: status = "доставил"
    API-->>U: ✅ Посылка доставлена!
```

## 🗺️ ER-диаграмма базы данных

```mermaid
erDiagram
    PIGEON ||--o{ DELIVERY : "осуществляет"
    PARCEL ||--|| DELIVERY : "доставляется"
    USER ||--o{ PARCEL : "отправляет"
    USER ||--o{ PIGEON : "владеет"
    
    PIGEON {
        int id PK
        string name
        float speed_kmh
        float reliability
        string status
        string favorite_snack
    }
    
    PARCEL {
        int id PK
        string type
        float weight_grams
        string from_address
        string to_address
        datetime created_at
    }
    
    DELIVERY {
        int id PK
        int pigeon_id FK
        int parcel_id FK
        datetime started_at
        datetime delivered_at
    }
```

## 📊 График нагрузки голубей

```mermaid
xychart-beta
    title "Доставки по дням недели"
    x-axis ["Пн", "Вт", "Ср", "Чт", "Пт", "Сб", "Вс"]
    y-axis "Количество доставок" 0 --> 50
    bar [12, 19, 25, 30, 45, 38, 15]
```

## 🗂️ Структура папок проекта

```
pigeonpost/
├── 📄 main.py              # Точка входа
├── 📄 requirements.txt     # Зависимости
├── 📄 test_main.py         # Тесты
├── 📁 .github/
│   └── 📁 workflows/
│       └── 📄 ci.yml       # CI/CD пайплайн
├── 📁 actions-runner/      # Self-hosted runner
└── 📁 docs/                # Документация
```

## 🎨 Цветовая схема статусов

| Статус | Цвет | Эмодзи | Описание |
|:------:|:----:|:------:|----------|
| `отдыхает` | 🟢 Зелёный | 🕊️ | Голубь на базе |
| `летит` | 🔵 Синий | 💨 | В пути |
| `ест_семки` | 🟡 Жёлтый | 🌻 | Перекус |
| `заблудился` | 🟠 Оранжевый | 🌀 | Потерялся |
| `сбит_тапком` | 🔴 Красный | 🩴 | R.I.P. |
| `доставил` | 🟣 Фиолетовый | 🎉 | Успех! |
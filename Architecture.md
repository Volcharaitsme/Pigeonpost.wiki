### 📄 Страница 2: `Architecture` (архитектура)

```markdown
# 🏗️ Архитектура PigeonPost

## Общая схема

```mermaid
graph TD
    A[👤 Клиент] -->|HTTP REST| B[🌐 FastAPI Gateway]
    B --> C[🕊️ Pigeon Service]
    B --> D[📦 Parcel Service]
    B --> E[🗺️ Route Service]
    C --> F[(🗄️ SQLite DB)]
    D --> F
    E --> F
    C -->|Push| G[🔔 Alert Service]
    G -->|Telegram Bot| H[📱 Хозяин голубя]
    
    style A fill:#f9f,stroke:#333
    style B fill:#bbf,stroke:#333
    style F fill:#bfb,stroke:#333
    style G fill:#fbb,stroke:#333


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
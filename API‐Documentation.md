# 📡 API Документация

## 🔗 Base URL

```
http://localhost:8000/api/v1
```

---

## 🕊️ Эндпоинты: Голуби

### `GET /pigeons` — Список всех голубей

**Query параметры:**

| Параметр | Тип | Обязательный | Описание |
|----------|-----|:------------:|----------|
| `status` | string | ❌ | Фильтр по статусу |

**Пример запроса:**
```bash
curl http://localhost:8000/api/v1/pigeons?status=летит
```

**Пример ответа (200 OK):**
```json
[
  {
    "id": 1,
    "name": "Геннадий",
    "status": "летит",
    "speed_kmh": 65,
    "reliability": 0.73,
    "favorite_snack": "семечки"
  }
]
```

---

### `POST /pigeons` — Зарегистрировать голубя

**Request Body:**
```json
{
  "name": "Валентина",
  "speed_kmh": 80,
  "reliability": 0.95,
  "favorite_snack": "хлебные крошки"
}
```

**Валидация полей:**

| Поле | Тип | Ограничения |
|------|-----|-------------|
| `name` | string | 2-50 символов |
| `speed_kmh` | float | > 0, < 200 |
| `reliability` | float | [0, 1] |
| `favorite_snack` | string | опционально |

---

## 📦 Эндпоинты: Посылки

### `POST /parcels` — Отправить посылку

```json
{
  "pigeon_id": 1,
  "type": "бабушкин пирожок",
  "weight_grams": 350,
  "from_address": "Общага, комн. 404",
  "to_address": "Деревня Нижние Пупки"
}
```

> [!CAUTION]
> Вес посылки не должен превышать 1000 грамм. Иначе голубь не взлетит.

---

## 🚦 Коды ответов

| Код | Значение | Когда возвращается | Комментарий |
|:---:|----------|-------------------|-------------|
| `200` | ✅ OK | Успешный запрос | Голубь доволен |
| `201` | 🎉 Created | Ресурс создан | Новый голубь зарегистрирован |
| `400` | ⚠️ Bad Request | Ошибка валидации | Слишком тяжёлая посылка |
| `404` | 🔍 Not Found | Ресурс не найден | Голубь улетел и не вернулся |
| `418` | 🫖 I'm a teapot | Пасхалка | Голубь притворяется чайником |
| `429` | 🐌 Too Many Requests | Превышен лимит | Голубь устал, дайте семечек |
| `500` | 💥 Server Error | Внутренняя ошибка | Голубь сел на сервер |

---

## 🧪 Примеры использования

<details>
<summary><b>🐍 Python (requests)</b></summary>

```python
import requests

# Создать голубя
response = requests.post(
    "http://localhost:8000/api/v1/pigeons",
    json={
        "name": "Геннадий",
        "speed_kmh": 65,
        "reliability": 0.73
    }
)
print(response.json())
```

</details>

<details>
<summary><b>💻 JavaScript (fetch)</b></summary>

```javascript
const response = await fetch('http://localhost:8000/api/v1/pigeons', {
  method: 'POST',
  headers: { 'Content-Type': 'application/json' },
  body: JSON.stringify({
    name: 'Геннадий',
    speed_kmh: 65,
    reliability: 0.73
  })
});
const data = await response.json();
console.log(data);
```

</details>

<details>
<summary><b>🖥️ cURL</b></summary>

```bash
curl -X POST http://localhost:8000/api/v1/pigeons \
  -H "Content-Type: application/json" \
  -d '{"name":"Геннадий","speed_kmh":65,"reliability":0.73}'
```

</details>
# 🔌 Технічна документація API (ClimaSense REST API)

**ClimaSense API** дозволяє зовнішнім застосункам, скриптам розумного будинку та IoT-шлюзам отримувати актуальні показники мікроклімату, завантажувати історію вимірювань і створювати правила сповіщень.

* **Базовий URL:** `https://api.climasense.example.com/v1`
* **Формат даних:** `application/json`
* **Автентифікація:** заголовок `Authorization: Bearer <YOUR_API_TOKEN>`
---

## 📡 Опис Endpoint'ів

### 1. Отримати поточні показники клімату в кімнаті

Повертає останні зафіксовані дані з датчиків для вказаної кімнати.

* **Метод та шлях:** `GET /rooms/{room_id}/climate`

**Приклад запиту:**
```http
GET /v1/rooms/room_102/climate HTTP/1.1
Host: api.climasense.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
```
**Приклад відповіді (200 OK):**
```json
{
  "room_id": "room_102",
  "room_name": "Спальня",
  "updated_at": "2026-12-05T15:30:00Z",
  "metrics": {
    "temperature_c": 21.6,
    "humidity_percent": 46,
    "co2_ppm": 640,
    "aqi": 18
  },
  "status": "optimal"
}
```
---

### 2. Створити правило кліматичного сповіщення

Додає нове правило контролю, за яким система надсилатиме повідомлення у разі перевищення вказаного порогу.

* **Метод та шлях:** `POST /alerts/rules`

**Приклад запиту:**
```http
POST /v1/alerts/rules HTTP/1.1
Host: api.climasense.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
Content-Type: application/json

{
  "room_id": "room_102",
  "parameter": "co2_ppm",
  "condition": "greater_than",
  "threshold": 1000,
  "channel": "telegram"
}
```
**Приклад відповіді (`201 Created`):**
```json
{
  "rule_id": "rule_849",
  "room_id": "room_102",
  "parameter": "co2_ppm",
  "condition": "greater_than",
  "threshold": 1000,
  "channel": "telegram",
  "is_active": true
}
```
---

### 3. Отримати історію вимірювань за період

Повертає масив погодинних середніх значень температури та вологості за обраний проміжок часу.

 * **Метод та шлях:** `GET /rooms/{room_id}/history?period=24h`

**Приклад запиту:**
```http
GET /v1/rooms/room_102/history?period=24h HTTP/1.1
Host: api.climasense.example.com
Authorization: Bearer eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9
```
**Приклад відповіді (`200 OK`):**
```json
{
  "room_id": "room_102",
  "period": "24h",
  "records": [
    {
      "timestamp": "2026-12-05T14:00:00Z",
      "temperature_c": 22.0,
      "humidity_percent": 45
    },
    {
      "timestamp": "2026-12-05T15:00:00Z",
      "temperature_c": 21.8,
      "humidity_percent": 46
    }
  ]
}
```
---

## ⚠️ Коди стану та помилок HTTP

| Код | Статус | Опис та причина виникнення |
| :---: | :--- | :---|
| **200** | `OK` | Запит виконано успішно, дані повернуто у тілі відповіді. |
| **201** | `Created` | Новий ресурс (правило сповіщення) успішно створено. |
| **400** | `Bad Request` | Некоретний формат JSON або неприпустиме значення параметра (наприклад, від'ємний поріг СО_2). |
| **401** | `Unauthorized` | Відсутній або недійсний API-токен у заголовку `Authorization`. |
| **404** | `Not Found` | Кімната або датчик із вказаним `room_id` не знайдено в системі. |
| **500** | `Internal Server Error` | Внутрішня помилка сервера під час обробки запиту або збою бази телеметрії. |

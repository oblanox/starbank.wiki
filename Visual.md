# Документация API Swagger для StarBank

## 📌 Как использовать Swagger UI?
Swagger UI позволяет **интерактивно исследовать API** без написания кода.  
Чтобы открыть Swagger UI:
1. Запустите сервер StarBank.
2. Перейдите в браузере по адресу:  
   ```
   http://localhost:8080/swagger-ui.html
   ```
3. Выберите интересующий **эндпоинт** и выполните запрос.

---

## 🔹 **API рекомендаций**
### Получение рекомендаций для пользователя
**Описание:**  
Возвращает список рекомендаций для пользователя на основе его транзакций.

**Запрос:**
```http
GET /recommendation/{userId}
```
**Ответ:**
```json
{
    "user_id": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
    "recommendations": [
        {
            "name": "Простой кредит",
            "id": "ab138afb-f3ba-4a93-b74f-0fcee86d447f",
            "text": "Откройте мир выгодных кредитов с нами!"
        }
    ]
}
```
**Swagger-аннотации в коде:**
```java
@GetMapping("/{userId}")
@Operation(summary = "Получить рекомендации по ID пользователя.", description = "Возвращает рекомендации для указанного пользователя.")
@ApiResponses(value = {
    @ApiResponse(responseCode = "200", description = "Успешный запрос, возвращает рекомендации",
                 content = @Content(schema = @Schema(implementation = RecommendationResponse.class)))
})
```
[Файл `RecommendationController.java`](./src/main/java/com/skypro/starbank/controller/RecommendationController.java)

---

### Получение рекомендаций по имени пользователя
**Описание:**  
Позволяет получить рекомендации по имени пользователя.

**Запрос:**
```http
GET /recommendation/username/{username}
```
**Ответ (если пользователь найден):**
```json
{
    "user_id": "cd515076-5d8a-44be-930e-8d4fcb79f42d",
    "recommendations": []
}
```
**Swagger-аннотации в коде:**
```java
@GetMapping("/username/{username}")
@Operation(summary = "Получить рекомендации по имени пользователя.", description = "Возвращает рекомендации для указанного имени.")
```
[Файл `RecommendationServiceImpl.java`](./src/main/java/com/skypro/starbank/service/RecommendationServiceImpl.java)

---

## 🔹 **API управления правилами**
### Создание нового набора правил
**Описание:**  
Позволяет создать новый набор правил для рекомендаций.

**Запрос:**
```http
POST /rule
```
**Тело запроса:**
```json
{
    "product_name": "Простой кредит",
    "product_id": "ab138afb-f3ba-4a93-b74f-0fcee86d447f",
    "product_text": "Откройте мир выгодных кредитов с нами!",
    "rule": [
        {
            "query": "USER_OF",
            "arguments": ["CREDIT"],
            "negate": true
        }
    ]
}
```
**Swagger-аннотации в коде:**
```java
@PostMapping
@Operation(summary = "Создать новый набор правил.", description = "Создает новый набор правил и возвращает его.")
```
[Файл `RuleController.java`](./src/main/java/com/skypro/starbank/controller/RuleController.java)

---

### Удаление набора правил
**Описание:**  
Удаляет набор правил по ID.

**Запрос:**
```http
DELETE /rule/{ruleId}
```
**Swagger-аннотации в коде:**
```java
@DeleteMapping("/{ruleId}")
@Operation(summary = "Удалить набор правил по ID.", description = "Удаляет набор правил с указанным ID.")
```
[Файл `RuleController.java`](./src/main/java/com/skypro/starbank/controller/RuleController.java)

---

### Получение статистики срабатываний правил
**Описание:**  
Позволяет узнать, сколько раз сработало каждое правило.

**Запрос:**
```http
GET /rule/stats
```
**Ответ:**
```json
{
    "stats": [
        {
            "rule_id": "12345",
            "count": "150"
        }
    ]
}
```
**Swagger-аннотации в коде:**
```java
@GetMapping("/stats")
@Operation(summary = "Получить статистику срабатывания правил", description = "Возвращает детальную статистику всех правил рекомендаций.")
```
[Файл `RuleController.java`](./src/main/java/com/skypro/starbank/controller/RuleController.java)

---

## 🔹 **API управления сервисом**
### Очистка кеша рекомендаций
**Описание:**  
Очищает кеш и обновляет базу данных.

**Запрос:**
```http
POST /management/clear-caches
```
**Swagger-аннотации в коде:**
```java
@PostMapping("/clear-caches")
@Operation(summary = "Очистить кэши", description = "Очищает все кэши и обновляет базу данных.")
```
[Файл `ManagementController.java`](./src/main/java/com/skypro/starbank/controller/ManagementController.java)

---

### Получение информации о сервисе
**Описание:**  
Возвращает название и версию сервиса.

**Запрос:**
```http
GET /management/info
```
**Ответ:**
```json
{
    "name": "starbank-recommendation",
    "version": "1.0.0"
}
```
**Swagger-аннотации в коде:**
```java
@GetMapping("/info")
@Operation(summary = "Получить информацию о сервисе", description = "Возвращает название и версию сервиса.")
```
[Файл `ManagementController.java`](./src/main/java/com/skypro/starbank/controller/ManagementController.java)



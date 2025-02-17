# 📌 Telegram Bot в проекте StarBank

## 🔹 Общая концепция
Бот Telegram интегрирован с системой **StarBank** и позволяет пользователям получать персонализированные банковские рекомендации. 

Бот реализует обработку команд и взаимодействие с системой рекомендаций через API. Основные функции:
- Обработка команд `/start`, `/help`, `/recommend`.
- Взаимодействие с сервисом рекомендаций.
- Логирование работы бота.

## 🔹 Основные компоненты
### 📌 `TelegramBot`
**Файл:** [`TelegramBot.java`](./src/main/java/com/skypro/starbank/bots/TelegramBot.java)
**Описание:**
- Основной обработчик сообщений Telegram.
- Направляет команды соответствующим обработчикам (`BotHandler`).
- Обрабатывает входящие сообщения и вызывает `handleMessage()`.

**Методы:**
```java
@Override
public void onUpdateReceived(Update update);
```
**Описание:**
- Получает обновления из Telegram.
- Определяет команду пользователя.
- Передает команду соответствующему `BotHandler`.

```java
@EventListener
public void handleTelegramMessageEvent(TelegramMessageEvent event);
```
**Описание:**
- Отправляет сообщения в Telegram через `TelegramMessageEvent`.
- Используется для обработки событий, связанных с отправкой сообщений пользователю.

---

### 📌 `BotService`
**Файл:** [`[BotService.java](https://chatgpt.com/g/g-p-6785a1bda8608191bcdd0bbe14b49551-bank-star/c/src/main/java/com/skypro/starbank/service/BotService.java)`](./src/main/java/com/skypro/starbank/service/BotService.java)
**Описание:**
- Интерфейс для взаимодействия с Telegram Bot.

**Методы:**
```java
void sendMessage(long chatId, String text);
```
- Отправляет текстовое сообщение пользователю по `chatId`.

```java
String getBotRecommendationByUsername(String username);
```
- Получает рекомендации по имени пользователя, обращаясь к сервису рекомендаций.

```java
List<String> giveMessageArguments(String messageText);
```
- Разбирает текст сообщения, извлекая аргументы команды.

---

### 📌 `TelegramBotServiceImpl`
**Файл:** [`[TelegramBotServiceImpl.java](https://chatgpt.com/g/g-p-6785a1bda8608191bcdd0bbe14b49551-bank-star/c/src/main/java/com/skypro/starbank/service/TelegramBotServiceImpl.java)`](./src/main/java/com/skypro/starbank/service/TelegramBotServiceImpl.java)
**Описание:**
- Реализация сервиса бота.
- Получает рекомендации через `RecommendationService`.
- Формирует и отправляет ответ пользователю.

**Методы:**
```java
public String getBotRecommendationByUsername(String username);
```
- Выполняет запрос к сервису рекомендаций по имени пользователя.
- Возвращает сформированное сообщение с результатом.

```java
public void sendMessage(long chatId, String text);
```
- Создает и отправляет `SendMessage` объект в Telegram.

---

## 🔹 Обработчики команд
### 📌 `BotHandler`
**Файл:** [`[BotHandler.java](https://chatgpt.com/g/g-p-6785a1bda8608191bcdd0bbe14b49551-bank-star/c/src/main/java/com/skypro/starbank/service/bothandlers/BotHandler.java)`](./src/main/java/com/skypro/starbank/service/bothandlers/BotHandler.java)
**Описание:**
- Интерфейс для обработчиков команд.

**Методы:**
```java
void handleMessage(long chatId, String messageText) throws TelegramApiException;
```
- Обрабатывает сообщение, полученное от пользователя.
- Может выбросить исключение `TelegramApiException`, если обработка завершилась ошибкой.

```java
String getDescription();
```
- Возвращает текстовое описание команды.

```java
String getCommand();
```
- Возвращает ключевое слово команды.

---

### 📌 `RecommendationMessageHandler`
**Файл:** [`[RecommendationMessageHandler.java](https://chatgpt.com/g/g-p-6785a1bda8608191bcdd0bbe14b49551-bank-star/c/src/main/java/com/skypro/starbank/service/bothandlers/telegram/RecommendationMessageHandler.java)`](./src/main/java/com/skypro/starbank/service/bothandlers/telegram/RecommendationMessageHandler.java)
**Описание:**
- Обрабатывает команду `/recommend`.
- Запрашивает рекомендации для пользователя и отправляет их в чат.

**Методы:**
```java
@Override
public void handleMessage(long chatId, String messageText);
```
- Извлекает имя пользователя из команды.
- Запрашивает рекомендации через `BotService`.
- Отправляет результат пользователю.

---

### 📌 `StartMessageHandler`
**Файл:** [`[StartMessageHandler.java](https://chatgpt.com/g/g-p-6785a1bda8608191bcdd0bbe14b49551-bank-star/c/src/main/java/com/skypro/starbank/service/bothandlers/telegram/StartMessageHandler.java)`](./src/main/java/com/skypro/starbank/service/bothandlers/telegram/StartMessageHandler.java)
**Описание:**
- Обрабатывает команду `/start`.
- Отправляет приветственное сообщение.

**Методы:**
```java
@Override
public void handleMessage(long chatId, String messageText);
```
- Отправляет приветственное сообщение пользователю с описанием возможностей бота.

---

### 📌 `HelpMessageHandler`
**Файл:** [`[HelpMessageHandler.java](https://chatgpt.com/g/g-p-6785a1bda8608191bcdd0bbe14b49551-bank-star/c/src/main/java/com/skypro/starbank/service/bothandlers/telegram/HelpMessageHandler.java)`](./src/main/java/com/skypro/starbank/service/bothandlers/telegram/HelpMessageHandler.java)
**Описание:**
- Обрабатывает команду `/help`.
- Отправляет справку по командам.

**Методы:**
```java
@Override
public void handleMessage(long chatId, String messageText) throws TelegramApiException;
```
- Отправляет справку по доступным командам (`/start`, `/help`, `/recommend`).

---

## 📌 Итог
- **TelegramBot** – основной обработчик сообщений.
- **BotService** – сервис отправки сообщений и работы с API рекомендаций.
- **Обработчики (`BotHandler`)** отвечают за обработку команд.
- **API интеграция** позволяет получать рекомендации пользователей.

Этот документ поможет программистам быстро разобраться в коде Telegram Bot. 🚀
```
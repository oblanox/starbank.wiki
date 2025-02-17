# 📌 Инструкция по настройке Telegram Bot в StarBank

## 🔹 1. Как создать бота в Telegram
Для работы **StarBank Telegram Bot** сначала нужно создать бота в Telegram.

### 📌 Шаги:
1. Откройте Telegram и найдите бота [BotFather](https://t.me/BotFather).
2. Отправьте команду `/newbot`.
3. Введите **имя бота** (отображаемое название).
4. Введите **юзернейм бота** (должен заканчиваться на `bot`, например `StarBankBot`).
5. BotFather сгенерирует **токен** (например, `123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11`).
6. Сохраните токен – он понадобится для настройки сервиса.

## 🔹 2. Настройка бота в проекте StarBank
После создания бота нужно подключить его к системе **StarBank**.

### 📌 Указание параметров бота
Параметры можно задать **в VM options**, переменных окружения или в `application.properties`.

#### 🔹 Через VM options:
```sh
-Dtelegram-botname=StarBankBot 
-Dtelegram-token=123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11 
-Dtelegram-default-command=help
</code></pre>
<h4>🔹 Через переменные окружения:</h4>
<pre><code class="language-sh">export TELEGRAM_BOTNAME=StarBankBot
export TELEGRAM_TOKEN=123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11
export TELEGRAM_DEFAULT_COMMAND=help
</code></pre>
<h4>🔹 В <code inline="">application.properties</code>:</h4>
<pre><code class="language-properties">telegram.bot.username=StarBankBot
telegram.bot.token=123456:ABC-DEF1234ghIkl-zyx57W2v1u123ew11
telegram.bot.default-command=help
</code></pre>
<h2>🔹 3. Запуск бота</h2>
<p>После настройки запустите приложение:</p>
<pre><code class="language-sh">mvn spring-boot:run
</code></pre>
<p>Бот автоматически подключится к Telegram и начнёт принимать команды.</p>
<h2>🔹 4. Доступные команды бота</h2>

Команда | Описание
-- | --
/start | Вывести приветственное сообщение
/help | Показать справку по командам
/recommend <username> | Получить рекомендации для пользователя


<h2>🔹 5. Проверка работы бота</h2>
<ol>
<li>Откройте Telegram и найдите своего бота по юзернейму.</li>
<li>Отправьте команду <code inline="">/start</code> – бот должен ответить приветственным сообщением.</li>
<li>Попробуйте <code inline="">/help</code>, чтобы проверить описание команд.</li>
<li>Введите <code inline="">/recommend Имя Фамилия</code> – бот должен отправить список рекомендаций.</li>
</ol>
<h2>📌 Итог</h2>
<ul>
<li><strong>Создайте бота в Telegram через BotFather</strong>.</li>
<li><strong>Настройте параметры в VM options, переменных окружения или <code inline="">application.properties</code></strong>.</li>
<li><strong>Запустите сервис, и бот начнёт работать автоматически</strong>.</li>
<li><strong>Проверьте работу команд через Telegram</strong>.</li>
</ul>
<p>Теперь ваш Telegram Bot готов к работе! 🚀</p>
<pre><code></code></pre></body></html><!--EndFragment-->
</body>
</html>
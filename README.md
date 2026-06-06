# 🚗 JDM Auto Poster Bot

Telegram-бот, который автоматически ведёт твой JDM-канал:
анализирует стиль твоих постов и генерирует похожие с красивыми фото каждые 3 часа.

---

## ⚙️ Что нужно получить (всё бесплатно)

### 1. Telegram Bot Token
1. Открой Telegram → найди **@BotFather**
2. Напиши `/newbot`
3. Придумай имя и username боту
4. Скопируй токен → вставь в `config.py` → `TELEGRAM_BOT_TOKEN`

### 2. Добавь бота в канал как администратора
1. Открой свой канал → Управление → Администраторы
2. Добавь своего бота
3. Дай права: **Публикация сообщений**

### 3. ID канала
- Если канал публичный: просто `@username_канала`
- Если приватный: перешли любой пост в @userinfobot → скопируй ID

Вставь в `config.py` → `TELEGRAM_CHANNEL_ID`

### 4. Google Gemini API Key (для генерации текста — БЕСПЛАТНО)
1. Зайди на https://aistudio.google.com
2. Нажми **Get API Key** → Create API key
3. Скопируй ключ → вставь в `config.py` → `GEMINI_API_KEY`

### 5. Unsplash API Key (для фото — БЕСПЛАТНО)
1. Зарегистрируйся на https://unsplash.com/developers
2. New Application → заполни форму
3. Скопируй **Access Key** (не Secret Key!)
4. Вставь в `config.py` → `UNSPLASH_ACCESS_KEY`

---

## 📝 Настройка стиля

Открой `config.py` и вставь **2-3 своих реальных поста** в `EXAMPLE_POSTS`:

```python
EXAMPLE_POSTS = [
    """
    Здесь твой первый пост из канала...
    #хэштеги
    """,
    """
    Здесь твой второй пост...
    """,
]
```

Чем точнее примеры — тем лучше бот имитирует твой стиль!

---

## 🚀 Запуск

### Локально (для теста)

```bash
# 1. Установи зависимости
pip install -r requirements.txt

# 2. Тестовый прогон (генерирует 1 пост, спрашивает публиковать или нет)
python bot.py --test

# 3. Запуск бота в рабочем режиме
python bot.py
```

### На Railway.app (бесплатный хостинг, работает 24/7)

1. Зарегистрируйся на https://railway.app
2. New Project → Deploy from GitHub (загрузи папку)
3. В разделе **Variables** добавь переменные:
   ```
   TELEGRAM_BOT_TOKEN = твой_токен
   TELEGRAM_CHANNEL_ID = @твой_канал
   GEMINI_API_KEY = твой_ключ
   UNSPLASH_ACCESS_KEY = твой_ключ
   ```
4. Railway автоматически запустит бота через `Procfile`

> ⚠️ Если используешь Railway, в начале `config.py` добавь:
> ```python
> import os
> GEMINI_API_KEY = os.environ.get("GEMINI_API_KEY", "YOUR_GEMINI_KEY")
> TELEGRAM_BOT_TOKEN = os.environ.get("TELEGRAM_BOT_TOKEN", "YOUR_BOT_TOKEN")
> TELEGRAM_CHANNEL_ID = os.environ.get("TELEGRAM_CHANNEL_ID", "@your_channel")
> UNSPLASH_ACCESS_KEY = os.environ.get("UNSPLASH_ACCESS_KEY", "YOUR_UNSPLASH_KEY")
> ```

---

## 📱 Команды управления (в личке с ботом)

| Команда | Действие |
|---------|----------|
| `/start` | Приветствие и список команд |
| `/post` | Опубликовать пост прямо сейчас |
| `/next` | Когда следующий автопост |
| `/status` | Статус бота |

---

## 📁 Структура проекта

```
jdm_bot/
├── bot.py              # главный файл, точка входа
├── config.py           # все настройки и токены
├── style_analyzer.py   # анализ стиля твоего канала (Gemini)
├── generator.py        # генерация постов (Gemini)
├── image_finder.py     # поиск фото (Unsplash)
├── publisher.py        # публикация в Telegram
├── scheduler.py        # планировщик (каждые 3 часа)
├── requirements.txt    # зависимости Python
├── Procfile            # для Railway деплоя
└── README.md           # эта инструкция
```

---

## 🔧 Настройка интервала

В `config.py`:
```python
POST_INTERVAL_HOURS = 3  # меняй на любое число
```

---

## ❓ Частые проблемы

**Бот не публикует в канал:**
→ Убедись, что бот добавлен как администратор с правом публикации

**Ошибка Gemini API:**
→ Проверь ключ на https://aistudio.google.com

**Фото не находятся:**
→ Проверь Unsplash Access Key (не Secret Key!)

**Бот останавливается:**
→ На Railway такого не будет. Локально — держи терминал открытым

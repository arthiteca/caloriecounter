# Calorie Counter Telegram Bot

## Быстрый запуск

### 1. Установка зависимостей
```bash
python -m venv venv
venv\Scripts\activate  # Windows
pip install -r requirements.txt
```

### 2. Настройка токенов
```bash
python create_env.py
```
Или создайте `.env` вручную:
```
TELEGRAM_BOT_TOKEN=ваш_токен
OPENAI_API_KEY=ваш_ключ
```

### 3. Генерация ключей доступа
```bash
python generate_keys.py
```

### 4. Проверка настройки
```bash
python check_setup.py
```

### 5. Запуск бота
```bash
python bot.py
```

## Windows (батники)
- `install.bat` - установка
- `create_env.bat` - настройка токенов
- `generate_keys.bat` - генерация ключей
- `check_setup.bat` - проверка
- `start_bot.bat` - запуск

## Команды бота
- `/start` - начало работы
- `/activate` - активация ключа
- `/key_info` - информация о ключе
- `/stats` - статистика за день
- `/history` - история приёмов пищи


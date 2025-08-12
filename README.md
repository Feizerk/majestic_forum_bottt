# MajesticForum Bot (Render Deploy)

## Запуск на Render

1. Загрузите эту папку в GitHub репозиторий.
2. Перейдите на https://render.com → New → Web Service.
3. Выберите репозиторий.
4. Build Command: `pip install -r requirements.txt`
5. Start Command: `python bot.py`
6. Добавьте переменные окружения:
   - BOT_TOKEN = токен вашего бота
   - FORUM_URL = ссылка на форум
7. Deploy.

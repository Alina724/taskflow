# TaskFlow

Учебный сервис для управления проектами и задачами. Реализован на Flask с хранением данных в SQLite.

## Возможности

- CRUD задач с валидацией статуса
- Проекты и связь «проект → задачи»
- Комментарии к задачам
- Регистрация и вход пользователя (bcrypt)
- JSON-обработчики ошибок 404 и 500
- Логирование в app.log
- Автоматическая проверка кода через GitHub Actions

## Установка

```bash
git clone https://github.com/Alina724/taskflow.git
cd taskflow
python -m venv venv
source venv/Scripts/activate   # Windows
python -m pip install -r requirements.txt
```

## Запуск

```bash
cd backend
python app.py
```

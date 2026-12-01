# habits-service

### Установка
```commandline
git clone https://github.com/Sergius-hub/habits-service.git
```

### Настройка
На сервере создайте файл .env
```.env
DJANGO_SECRET_KEY=<>
# Postgres
POSTGRES_DB=<>
POSTGRES_USER=<>
POSTGRES_PASSWORD=<>
# Redis
REDIS_PASSWORD=<>
# Кэширование
CACHE_LOCATION=redis://127.0.0.1:6379/0
#TG
#TG_API_KEY=<TG_API_KEY>
```

### Зависимости
Установите зависимости
```requirements.txt
celery==5.6.3 ; python_version >= "3.14" and python_version < "4.0"
coverage==7.17.0 ; python_version >= "3.14" and python_version < "4.0"
django-cors-headers==4.9.0 ; python_version >= "3.14" and python_version < "4.0"
django-celery-beat-next==2.10.0 ; python_version >= "3.14" and python_version < "4.0"
django-filter==26.1 ; python_version >= "3.14" and python_version < "4.0"
django==6.1.1 ; python_version >= "3.14" and python_version < "4.0"
djangorestframework-simplejwt==5.5.1 ; python_version >= "3.14" and python_version < "4.0"
djangorestframework==3.18.1 ; python_version >= "3.14" and python_version < "4.0"
drf-yasg==1.21.18 ; python_version >= "3.14" and python_version < "4.0"
pillow==12.3.0 ; python_version >= "3.14" and python_version < "4.0"
psycopg==3.3.6 ; python_version >= "3.14" and python_version < "4.0"
python-dotenv==1.2.3 ; python_version >= "3.14" and python_version < "4.0"
redis==8.1.0 ; python_version >= "3.14" and python_version < "4.0"
requests==2.34.2 ; python_version >= "3.14" and python_version < "4.0"
stripe==16.0.0 ; python_version >= "3.14" and python_version < "4.0"
gunicorn==27.0.1 ; python_version >= "3.14" and python_version < "4.0"
flake8==7.5.0 ; python_version >= "3.14" and python_version < "4.0"
```

### flake8
Создайте файл .flake8
```flake8
[flake8]
max-line-length = 120
exclude =
    .git,
    .github,
    __pycache__,
    config/*,
    */migrations/*,
    manage.py,
    venv,
    .venv
ignore = E203, W503
```

### .dockerignore
Создайте файл исключений для контейнера (изменяется при сборке образа)
```.dockerignore
**
!config
!users
!habit
!health_check
!manage.py
!nginx
!requirements.txt
!.flake8
```

### Запуск и некоторые команды
```bash
# Остановка
docker compose -f docker-compose.yml -f docker-compose.prod.yml down
# Очистка от старых образов
docker system prune -a --volumes -f
# Запуск
docker compose -f docker-compose.yml -f docker-compose.prod.yml up -d --build
```
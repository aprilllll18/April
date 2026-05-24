# Solstice

An editorial dark-purple masonry layout for fine-art photographers

## Features
- User registration & authentication
- Public / private photo albums
- Bulk photo uploads
- Collaborator roles (viewer / contributor / admin)
- Full-text album search

## Quick Start

```bash
cd solstice
python -m venv venv
source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver 8007
```

Open http://localhost:8007

## Deploy (Render / Railway)
Set env vars: `SECRET_KEY`, `DATABASE_URL`, `DEBUG=False`, `ALLOWED_HOSTS`

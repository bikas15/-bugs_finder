FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
RUN DJANGO_DEBUG=true python manage.py collectstatic --no-input \
    && useradd --system --uid 10001 appuser

USER appuser
EXPOSE 8000
CMD ["sh", "-c", ": \"${DATABASE_URL:?Set DATABASE_URL to the hosted PostgreSQL database}\" && python manage.py migrate --no-input && exec gunicorn djangosessionauth.wsgi:application --bind 0.0.0.0:${PORT:-8000}"]

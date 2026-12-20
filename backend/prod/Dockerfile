FROM python:3.12-slim

WORKDIR /app

COPY requirements.txt ./

RUN pip install --no-cache-dir -r requirements.txt gunicorn

COPY app.py ./
COPY templates ./templates

EXPOSE 3002

CMD ["gunicorn", "--bind", "0.0.0.0:3002", "--access-logfile", "-", "app:app"]

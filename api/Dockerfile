FROM python:3.12-slim

WORKDIR /app

RUN groupadd --gid 10001 appgroup && useradd --uid 10001 --gid appgroup --create-home appuser

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

RUN chown -R 10001:10001 /app

USER 10001

EXPOSE 8000

CMD ["python", "app.py"]
FROM python:3.12-slim

WORKDIR /app

RUN addgroup --system appgroup && adduser --system --uid 10001 --ingroup appgroup appuser

COPY requirements.txt .

RUN pip install --no-cache-dir -r requirements.txt

COPY app.py .

RUN chown -R 10001:appgroup /app

USER 10001

EXPOSE 8000

CMD ["python", "app.py"]
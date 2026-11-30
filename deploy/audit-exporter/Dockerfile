FROM cgr.dev/chainguard/wolfi-base:latest

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    PYTHONPATH=/app

WORKDIR /app
COPY backend/requirements.txt ./requirements.txt
RUN apk add --no-cache ca-certificates py3.12-pip python-3.12 \
    && python3.12 -m pip install --break-system-packages --no-cache-dir -r requirements.txt boto3
COPY backend/app ./app
COPY scripts/export-audit-events.py ./scripts/export-audit-events.py

USER 10001:10001

ENTRYPOINT ["python3.12", "scripts/export-audit-events.py"]

FROM cgr.dev/chainguard/wolfi-base:latest

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    HOME=/tmp \
    TMPDIR=/tmp

WORKDIR /parser
COPY requirements.txt ./requirements.txt
RUN apk add --no-cache ca-certificates py3.12-pip python-3.12 \
    && python3.12 -m pip install --break-system-packages --no-cache-dir -r requirements.txt
COPY app.py ./app.py

RUN chown -R 10002:10002 /parser
USER 10002:10002

EXPOSE 8100
CMD ["python3.12", "-m", "uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8100"]


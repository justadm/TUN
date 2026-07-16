FROM python:3.12-slim

WORKDIR /app

ENV PYTHONDONTWRITEBYTECODE=1
ENV PYTHONUNBUFFERED=1
ENV SSL_CERT_FILE=/etc/ssl/certs/ca-certificates.crt

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates postgresql-client \
    && rm -rf /var/lib/apt/lists/*

COPY certs/mincifry/russian_trusted_root_ca.crt /usr/local/share/ca-certificates/
COPY certs/mincifry/russian_trusted_sub_ca.crt /usr/local/share/ca-certificates/
RUN update-ca-certificates

COPY services /app/services

CMD ["python", "-m", "services.ingestor.main"]

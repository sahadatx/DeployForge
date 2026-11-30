FROM public.ecr.aws/aws-cli/aws-cli:latest AS aws-cli

FROM python:3.13-slim-trixie AS python-runtime

FROM golang:1.26-trixie AS age-build
ARG AGE_VERSION=v1.2.1
WORKDIR /src
RUN git clone --depth 1 --branch "${AGE_VERSION}" https://github.com/FiloSottile/age.git . \
    && go get golang.org/x/crypto@v0.56.0 \
    && CGO_ENABLED=0 go build -trimpath -o /out/age ./cmd/age

FROM postgres:16-trixie

RUN apt-get update \
    && apt-get upgrade -y \
    && apt-get install -y --no-install-recommends bash coreutils ca-certificates \
    && rm -rf /var/lib/apt/lists/*
COPY --from=aws-cli /usr/local/aws-cli /usr/local/aws-cli
COPY --from=aws-cli /usr/local/bin/aws /usr/local/bin/aws
COPY --from=python-runtime /usr/local/bin/python3.13 /usr/local/bin/python3.13
COPY --from=python-runtime /usr/local/lib/libpython3.13.so.1.0 /usr/local/lib/libpython3.13.so.1.0
COPY --from=python-runtime /usr/local/lib/python3.13 /usr/local/lib/python3.13
COPY --from=age-build /out/age /usr/local/bin/age
RUN ln -s python3.13 /usr/local/bin/python3 \
    && ln -s python3 /usr/local/bin/python \
    && ldconfig \
    && rm -f /usr/local/bin/gosu /usr/local/bin/gosu-amd64
COPY scripts/backup-postgres-offsite.sh /usr/local/bin/deployforge-backup
COPY scripts/lib/postgres-url-to-env.py /usr/local/bin/lib/postgres-url-to-env.py
RUN chmod 0555 /usr/local/bin/deployforge-backup

USER 70:70
ENTRYPOINT ["/usr/local/bin/deployforge-backup"]

FROM golang:1.27-bookworm AS tools

ARG MONGODB_TOOLS_VERSION=100.20.1
ARG MONGODB_TOOLS_COMMIT=99fd6bc7140e31e0287a9b4ef7e03194d834c7f0

RUN apt-get update && \
    apt-get install -y --no-install-recommends libkrb5-dev && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /src
ADD --checksum=sha256:18de21d82915c912765abc4af809fff7b53505d395559defda6e1546e097b3e9 https://codeload.github.com/mongodb/mongo-tools/tar.gz/refs/tags/${MONGODB_TOOLS_VERSION} /tmp/mongodb-tools.tgz

RUN --mount=type=cache,target=/go/pkg/mod \
    --mount=type=cache,target=/root/.cache/go-build \
    tar -xzf /tmp/mongodb-tools.tgz --strip-components=1 && \
    go get golang.org/x/net@v0.65.0 && \
    for tool in bsondump mongodump mongoexport mongofiles mongoimport mongorestore mongostat mongotop; do \
        go build -mod=readonly -buildmode=pie -tags "gssapi failpoints" \
            -ldflags="-s -w -X main.VersionStr=${MONGODB_TOOLS_VERSION} -X main.GitCommit=${MONGODB_TOOLS_COMMIT}" \
            -o "/tools/$tool" "./$tool/main" || exit 1; \
    done

FROM ubuntu:24.04 AS build

ARG TARGETARCH
ARG AWS_CLI_VERSION=2.39.5

RUN apt-get update && \
    apt-get install -y --no-install-recommends ca-certificates curl unzip python3-venv && \
    rm -rf /var/lib/apt/lists/*

RUN case "$TARGETARCH" in \
        amd64) aws_arch=x86_64; \
            aws_sha256=fe0553306b3d001d162bc193d3b040027aab3466b9f910b50e702c122c0f3ff9 ;; \
        arm64) aws_arch=aarch64; \
            aws_sha256=ce7b03ebceed1dc6a0a8f27134a41a9a3b5671f09c57ab2e7fc6d43710dbaef3 ;; \
        *) echo "unsupported architecture: $TARGETARCH"; exit 1 ;; \
    esac && \
    curl -fsSL "https://awscli.amazonaws.com/awscli-exe-linux-${aws_arch}-${AWS_CLI_VERSION}.zip" -o /tmp/awscliv2.zip && \
    echo "$aws_sha256  /tmp/awscliv2.zip" | sha256sum -c - && \
    unzip -q /tmp/awscliv2.zip -d /tmp && \
    /tmp/aws/install && \
    rm -rf /tmp/awscliv2.zip /tmp/aws

RUN python3 -m venv /opt/venv && \
    printf '%s\n' \
        'pymongo==4.19.0 --hash=sha256:a5af9e52dfd18224474d5f54817ef2cbf06e313d100772a4a72aea8394037941 --hash=sha256:8f072289060739430d2ded949a196939c3e3ff8ba4469b40e4833b5f1d8b0943' \
        'dnspython==2.9.2 --hash=sha256:af15f7d385a6ae2fb35a796fde2138004c8c42c7389090e2addc83e3b3340fd8' > /tmp/requirements.txt && \
    /opt/venv/bin/pip install --no-cache-dir --only-binary=:all: --require-hashes -r /tmp/requirements.txt && \
    rm /tmp/requirements.txt

FROM ubuntu:24.04
LABEL maintainer="Serhiy Mitrovtsiy <mitrovtsiy@ukr.net>" \
      org.opencontainers.image.authors="Serhiy Mitrovtsiy <mitrovtsiy@ukr.net>" \
      org.opencontainers.image.source="https://github.com/exelban/baseimage" \
      org.opencontainers.image.title="baseimage:mongobackup"

ENV PATH=/opt/venv/bin:$PATH

RUN apt-get update && \
    apt-get upgrade -y --no-install-recommends && \
    apt-get install -y --no-install-recommends rsync curl git python3 ca-certificates libgssapi-krb5-2 && \
    rm -rf /var/lib/apt/lists/*

COPY --from=tools /tools/ /usr/local/bin/
COPY --from=build /usr/local/bin/ /usr/local/bin/
COPY --from=build /usr/local/aws-cli/ /usr/local/aws-cli/
COPY --from=build /opt/venv/ /opt/venv/

CMD ["/bin/bash"]

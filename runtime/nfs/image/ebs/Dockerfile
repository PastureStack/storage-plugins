ARG GO_IMAGE=golang:1.27.4-bookworm@sha256:4fa7c968ba93f1635670522dbb01a2c78150443e1385746924566079f36570ea
ARG RUNTIME_IMAGE=alpine:3.23@sha256:1beb0dc0a51de7ff38e3b5274078a2e0b81113ba5c7535e1a03d5913a5edbda3
ARG IMAGE_VERSION=v0.11.2

FROM ${GO_IMAGE} AS runtime-build
ARG IMAGE_VERSION
WORKDIR /src/runtime/nfs
COPY runtime/nfs/ ./
ENV CGO_ENABLED=0
RUN go build \
      -mod=vendor \
      -trimpath \
      -ldflags="-s -w -X main.VERSION=${IMAGE_VERSION}" \
      -o /out/pasturestack-storage-runtime \
      .

FROM ${RUNTIME_IMAGE}
ARG IMAGE_VERSION
LABEL org.opencontainers.image.source="https://github.com/PastureStack/storage-plugins" \
      org.opencontainers.image.description="PastureStack Amazon EBS storage driver for the compatible control plane." \
      org.opencontainers.image.licenses="Apache-2.0" \
      org.opencontainers.image.version="${IMAGE_VERSION}"
RUN apk add --no-cache \
    libcrypto3=3.5.9-r1 libssl3=3.5.9-r1 \
        musl=1.2.5-r24 \
        musl-utils=1.2.5-r24 \
        zlib=1.4-r0 \
        aws-cli=2.32.7-r0 \
        bash=5.3.3-r1 \
        ca-certificates=20261020-r0 \
        curl=8.23.0-r0 \
        e2fsprogs=1.47.3-r0 \
        jq=1.8.2-r0 \
        nvme-cli=2.16-r1 \
        util-linux=2.41.6-r1
# Same Alpine branch: update only already-installed vulnerable dependencies.
RUN set -eu; \
    set --; \
    for requirement in krb5-libs=1.22.3-r0 libexpat=2.11.0-r0 python3=3.12.16-r0 python3-pyc=3.12.16-r0 python3-pycache-pyc0=3.12.16-r0 pyc=3.12.16-r0; do \
        package=${requirement%%=*}; \
        if apk info --installed "$package" >/dev/null 2>&1; then set -- "$@" "$requirement"; fi; \
    done; \
    if [ "$#" -gt 0 ]; then apk add --upgrade --no-cache "$@"; fi

COPY --from=runtime-build /out/pasturestack-storage-runtime /usr/bin/
COPY runtime/nfs/image/ebs/pasturestack-ebs runtime/nfs/image/common/* /usr/bin/
RUN chmod 0755 \
      /usr/bin/start.sh \
      /usr/bin/update-control-plane-ca \
      /usr/bin/pasturestack-ebs && \
    aws --version && \
    pasturestack-storage-runtime --help >/dev/null
CMD ["start.sh", "pasturestack-storage-runtime", "--driver-name", "pasturestack-ebs"]

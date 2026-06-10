ARG RACON_VERSION=1.5.0
ARG RACON_GIT_COMMIT=a2cfcac281d312a73912a97d6d960404f516c389
ARG DEBIAN_MIRROR=http://deb.debian.org/debian
ARG DEBIAN_SECURITY_MIRROR=http://deb.debian.org/debian-security

FROM debian:12-slim AS builder

ARG RACON_VERSION
ARG RACON_GIT_COMMIT
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            build-essential \
            ca-certificates \
            cmake \
            git \
            pkg-config \
            zlib1g-dev; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

WORKDIR /tmp/build/racon

RUN set -eux; \
    git -c advice.detachedHead=false clone \
      --depth 1 \
      --branch "${RACON_VERSION}" \
      https://github.com/lbcb-sci/racon.git \
      .; \
    test "$(git rev-parse HEAD)" = "${RACON_GIT_COMMIT}"; \
    cmake -S . -B build \
      -DCMAKE_BUILD_TYPE=Release \
      -Dracon_build_tests=OFF \
      -Dracon_build_wrapper=OFF \
      -Dracon_enable_cuda=OFF; \
    cmake --build build -j"$(nproc)"; \
    cmake --install build --prefix /opt/racon; \
    mkdir -p \
      /opt/racon/share/doc/racon \
      /opt/racon/share/licenses/racon \
      /opt/racon/share/testdata; \
    install -m 0644 README.md /opt/racon/share/doc/racon/README.md; \
    install -m 0644 LICENSE /opt/racon/share/licenses/racon/LICENSE; \
    cp -a test/data/. /opt/racon/share/testdata/; \
    /opt/racon/bin/racon --version | grep -Fx "${RACON_VERSION}" >/dev/null; \
    /opt/racon/bin/racon --help 2>&1 | grep -F "usage: racon" >/dev/null; \
    tmp="$(mktemp -d)"; \
    cd "$tmp"; \
    /opt/racon/bin/racon -t 1 \
      /opt/racon/share/testdata/sample_reads.fastq.gz \
      /opt/racon/share/testdata/sample_overlaps.paf.gz \
      /opt/racon/share/testdata/sample_layout.fasta.gz \
      > polished.fa; \
    test -s polished.fa; \
    grep -F ">utg000001l" polished.fa >/dev/null; \
    grep -E "^[ACGTN]+$" polished.fa >/dev/null; \
    cd /; \
    rm -rf "$tmp"

FROM debian:12-slim

ARG RACON_VERSION
ARG DEBIAN_MIRROR
ARG DEBIAN_SECURITY_MIRROR

ENV DEBIAN_FRONTEND=noninteractive

RUN set -eux; \
    sed -i \
      -e "s|http://deb.debian.org/debian-security|${DEBIAN_SECURITY_MIRROR}|g" \
      -e "s|http://deb.debian.org/debian|${DEBIAN_MIRROR}|g" \
      /etc/apt/sources.list.d/debian.sources; \
    for attempt in 1 2 3 4 5 6; do \
      if apt-get -o Acquire::Retries=3 update \
       && apt-get -o Acquire::Retries=3 install -y --no-install-recommends \
            bash \
            libgcc-s1 \
            libstdc++6 \
            zlib1g; then \
        break; \
      fi; \
      if [ "$attempt" = "6" ]; then exit 1; fi; \
      apt-get clean; \
      rm -rf /var/lib/apt/lists/*; \
      sleep 5; \
    done; \
    rm -rf /var/lib/apt/lists/*

COPY --from=builder /opt/racon /opt/racon

ENV PATH=/opt/racon/bin:$PATH

RUN set -eux; \
    racon --version | grep -Fx "${RACON_VERSION}" >/dev/null; \
    racon --help 2>&1 | grep -F "usage: racon" >/dev/null; \
    racon --help 2>&1 | grep -F "<sequences> <overlaps> <target sequences>" >/dev/null; \
    ldd "$(command -v racon)" | grep -F "libz" >/dev/null; \
    test -s /opt/racon/share/doc/racon/README.md; \
    test -s /opt/racon/share/licenses/racon/LICENSE

RUN set -eux; \
    tmp="$(mktemp -d)"; \
    cd "$tmp"; \
    racon -t 1 \
      /opt/racon/share/testdata/sample_reads.fastq.gz \
      /opt/racon/share/testdata/sample_overlaps.paf.gz \
      /opt/racon/share/testdata/sample_layout.fasta.gz \
      > polished.fa; \
    test -s polished.fa; \
    grep -F ">utg000001l" polished.fa >/dev/null; \
    grep -E "^[ACGTN]+$" polished.fa >/dev/null; \
    cd /; \
    rm -rf "$tmp"

WORKDIR /root

ENV TAFFISH_ENV=TAFFISH
ENV TAFFISH_NAME=racon

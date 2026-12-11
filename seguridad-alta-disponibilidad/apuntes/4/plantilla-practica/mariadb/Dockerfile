FROM mariadb:11

# UTILIDADES DE DIAGNÓSTICO DE RED
RUN apt-get update && apt-get install -y --no-install-recommends \
    iptables \
    iproute2 \
    net-tools \
    dnsutils \
    iputils-ping \
    curl \
    wget \
    tcpdump \
    traceroute \
    netcat-openbsd \
    procps \
    dnsutils \
    && rm -rf /var/lib/apt/lists/*

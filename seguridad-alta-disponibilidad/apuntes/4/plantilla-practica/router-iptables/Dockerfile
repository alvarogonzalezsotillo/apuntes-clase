FROM ubuntu:24.04

ENV DEBIAN_FRONTEND=noninteractive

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
    netcat-openbsd \
    dnsutils \
    && rm -rf /var/lib/apt/lists/*

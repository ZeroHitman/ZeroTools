FROM debian:wheezy

# Ganti sources.list ke arsip Debian
RUN echo "deb http://archive.debian.org/debian wheezy main" > /etc/apt/sources.list && \
    echo "deb http://archive.debian.org/debian-security wheezy/updates main" >> /etc/apt/sources.list

# Konfigurasi apt untuk mengabaikan validasi waktu dan mengizinkan repo tidak aman (karena EOL)
RUN echo 'Acquire::Check-Valid-Until "false";' > /etc/apt/apt.conf.d/99no-check-valid-until && \
    echo 'Acquire::AllowInsecureRepositories "true";' > /etc/apt/apt.conf.d/99allow-insecure && \
    echo 'APT::Get::AllowUnauthenticated "true";' > /etc/apt/apt.conf.d/99allow-unauthenticated

# Update dan install dengan tambahan flag --force-yes
RUN apt-get update && \
    apt-get install -y --force-yes --no-install-recommends \
    gcc \
    make \
    libc6-dev \
    libc-bin \
    nano \
    wget \
    curl \
    ca-certificates \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /app
CMD ["/bin/bash"]

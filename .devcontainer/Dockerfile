FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04

# Install Java 24 (OpenJDK)
RUN apt-get update && export DEBIAN_FRONTEND=noninteractive \
    && apt-get -y install --no-install-recommends wget \
    && wget -q https://download.java.net/java/GA/jdk24/1f9ff9062db4449d8ca828c504ffae90/36/GPL/openjdk-24_linux-x64_bin.tar.gz -O /tmp/openjdk-24.tar.gz \
    && mkdir -p /usr/lib/jvm \
    && tar -xzf /tmp/openjdk-24.tar.gz -C /usr/lib/jvm \
    && rm /tmp/openjdk-24.tar.gz \
    && apt-get clean \
    && rm -rf /var/lib/apt/lists/*

# Set JAVA_HOME and update PATH
ENV JAVA_HOME=/usr/lib/jvm/jdk-24
ENV PATH="${JAVA_HOME}/bin:${PATH}"

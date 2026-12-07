ARG BUILD_FROM=ghcr.io/home-assistant/aarch64-base-python:3.13-alpine3.22
# hadolint ignore=DL3006
FROM ${BUILD_FROM}

# Set shell
SHELL ["/bin/bash", "-o", "pipefail", "-c"]

# armhf, armv7, aarch64, amd64, i386
ARG BUILD_ARCH=aarch64
ENV BUILD_ARCHI=${BUILD_ARCH}

# Other settings
ENV LANG=C.UTF-8
ENV DIYHUE_VERSION=virtual-lights
ENV DIYHUE_COMMIT=a32b878c36d3167c96d8b09aaab13b1aede93527
ENV DIYHUE_UI_VERSION=v2.0.3
ENV WORKING_DIR=/opt/hue-emulator

# Runtime tools (as upstream's own image): openssl runs the entertainment
# DTLS server (openssl s_server), faketime is used by genCert.sh, libcoap
# gives coap-client for the Tradfri gateway.
RUN apk add --no-cache openssl nmap psmisc iproute2 bluez libfaketime libcoap curl unzip \
    && ln -sf /usr/bin/coap-client-openssl /usr/local/bin/coap-client-gnutls

# Download diyHue-mod at the pinned commit and install its Python requirements
RUN mkdir -p ${WORKING_DIR} \
    && curl -fsSL -o /tmp/diyHue-mod.zip https://github.com/physicsG/diyHue-mod/archive/${DIYHUE_COMMIT}.zip \
    && unzip -qo /tmp/diyHue-mod.zip -d /tmp \
    && apk add --no-cache --virtual .build-deps build-base \
    && pip3 install --no-cache-dir -r /tmp/diyHue-mod-${DIYHUE_COMMIT}/requirements.txt \
    && apk del .build-deps \
    && cd /tmp/diyHue-mod-${DIYHUE_COMMIT}/BridgeEmulator \
    && cp -r flaskUI functions lights sensors HueObjects services configManager logManager \
             HueEmulator3.py githubInstall.sh genCert.sh openssl.conf ${WORKING_DIR}/ \
    && rm -rf /tmp/diyHue-mod.zip /tmp/diyHue-mod-${DIYHUE_COMMIT}

# Web interface
RUN curl -fsSL -o /tmp/diyHueUI.zip https://github.com/diyhue/diyHueUI/releases/download/${DIYHUE_UI_VERSION}/DiyHueUI-release.zip \
    && mkdir /tmp/diyhueUI \
    && unzip -qo /tmp/diyHueUI.zip -d /tmp/diyhueUI \
    && cp /tmp/diyhueUI/dist/index.html ${WORKING_DIR}/flaskUI/templates/ \
    && cp -r /tmp/diyhueUI/dist/assets ${WORKING_DIR}/flaskUI/ \
    && rm -rf /tmp/diyHueUI.zip /tmp/diyhueUI

# Set working directory
WORKDIR /opt/hue-emulator

# Copy additional local build files
COPY rootfs ./

# Modify user rights of additional files
RUN chmod +x ./genCert.sh && chmod a+x ./run.sh

# Build arguments
ARG BUILD_DATE
ARG BUILD_REF
ARG BUILD_VERSION

## Document volume
VOLUME ["/config"]

# Labels
LABEL \
	io.hass.name="diyHue-mod" \
	io.hass.description="Fully configurable diyHue (mod) Emulator" \
	io.hass.arch="${BUILD_ARCH}" \
	io.hass.type="addon" \
	io.hass.version=${BUILD_VERSION} \
	maintainer="diyHue <info@diyHue.org>" \
	org.opencontainers.image.title="diyHue" \
	org.opencontainers.image.description="Fully configurable diyHue Emulator" \
	org.opencontainers.image.vendor="diyHue" \
	org.opencontainers.image.authors="diyHue <info@diyHue.org>" \
	org.opencontainers.image.licenses="MIT" \
	org.opencontainers.image.url="diyHue.org" \
	org.opencontainers.image.source="https://github.com/diyhue/diyhue" \
	org.opencontainers.image.documentation="diyhue.readthedocs.io" \
	org.opencontainers.image.created=${BUILD_DATE} \
	org.opencontainers.image.revision=${BUILD_REF} \
	org.opencontainers.image.version=${BUILD_VERSION}

CMD [ "./run.sh" ]

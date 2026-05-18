FROM debian:bookworm-slim

WORKDIR /app

# Install dependencies, download and install xray, then clean up to reduce image size
RUN echo "📦 Installing system dependencies..." && \
    apt-get update && apt-get install -y --no-install-recommends \
    wget unzip ca-certificates \
    && echo "✅ Dependencies installed successfully" \
    && echo "⚙️  Downloading and installing xray..." \
    && wget -O /tmp/xray.zip https://github.com/XTLS/Xray-core/releases/download/v26.3.27/Xray-linux-64.zip \
    && unzip /tmp/xray.zip -d /tmp/xray_ext && chmod +x /tmp/xray_ext/xray \
    && mv /tmp/xray_ext/xray /usr/local/bin/xray \
    && echo "🧹 Cleaning up to reduce image size..." \
    && apt-get purge -y wget unzip \
    && apt-get autoremove -y \
    && rm -rf /var/lib/apt/lists/* /tmp/xray.zip /tmp/xray_ext \
    && echo "✅ Installation completed successfully"

COPY config.json /etc/config.json

# Create startup message with clear banner
RUN echo '#!/bin/bash' > /app/startup.sh && \
    echo 'echo ""' >> /app/startup.sh && \
    echo 'echo "╔════════════════════════════════════════════════════════════╗"' >> /app/startup.sh && \
    echo 'echo "║          🚀 G2RAY - XRAY SERVICE INITIALIZED 🚀           ║"' >> /app/startup.sh && \
    echo 'echo "╚════════════════════════════════════════════════════════════╝"' >> /app/startup.sh && \
    echo 'echo ""' >> /app/startup.sh && \
    echo 'echo "📋 Configuration:"' >> /app/startup.sh && \
    echo 'echo "   • Config File: /etc/config.json"' >> /app/startup.sh && \
    echo 'echo ""' >> /app/startup.sh && \
    echo 'echo "🔗 VLESS Connection Details:"' >> /app/startup.sh && \
    echo 'echo "   • Link: vless://550e8400-e29b-41d4-a716-446655440000@94.130.50.12:443"' >> /app/startup.sh && \
    echo 'echo "   • Encryption: none"' >> /app/startup.sh && \
    echo 'echo "   • Security: tls"' >> /app/startup.sh && \
    echo 'echo "   • Type: xhttp"' >> /app/startup.sh && \
    echo 'echo "   • Mode: packet-up"' >> /app/startup.sh && \
    echo 'echo "   • SNI: ${CODESPACE_NAME}-443.app.github.dev"' >> /app/startup.sh && \
    echo 'echo ""' >> /app/startup.sh && \
    echo 'echo "✨ Service is running and ready to accept connections..."' >> /app/startup.sh && \
    echo 'echo ""' >> /app/startup.sh && \
    echo 'exec /usr/local/bin/xray -c /etc/config.json' >> /app/startup.sh && \
    chmod +x /app/startup.sh

CMD ["/app/startup.sh"]
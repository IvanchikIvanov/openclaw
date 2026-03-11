# OpenClaw Proxy Setup (РФ / geo-restricted regions)

Обход 403 "Country, region, or territory not supported" при запуске OpenClaw на серверах в РФ.

## Быстрый старт

1. Скопировать `network` и `channels.telegram.proxy` из `openclaw.example.json` в свой `~/.openclaw/openclaw.json`
2. `cp .env.example ~/.openclaw/.env` и указать свой прокси
3. `openclaw gateway start --foreground`

## Варианты

**Env vars (рекомендуется):**
```bash
export HTTPS_PROXY="http://proxy:port" HTTP_PROXY="http://proxy:port" NO_PROXY="localhost,127.0.0.1"
openclaw gateway start --foreground
```

**Proxychains (если env не работает):**
```bash
# /etc/proxychains4.conf: [ProxyList] http proxy port
proxychains4 -q openclaw gateway start --foreground
```

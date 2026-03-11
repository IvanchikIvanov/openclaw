# OpenClaw config (proxy для РФ)

Установка на сервер:

```bash
# 1. Клонировать в ~/.openclaw
git clone https://github.com/IvanchikIvanov/openclaw.git ~/.openclaw
cd ~/.openclaw

# 2. Конфиг
cp openclaw.json.template openclaw.json
# Отредактировать openclaw.json: YOUR_TELEGRAM_BOT_TOKEN, YOUR_GATEWAY_TOKEN

# 3. API ключи
mkdir -p agents/main/agent
cp agents/main/agent/auth-profiles.json.example agents/main/agent/auth-profiles.json
# Вписать свой OpenAI key в auth-profiles.json

# 4. Прокси (.env)
cp .env.example .env
# Вписать свой прокси в .env

# 5. Инициализация (создаст identity, devices и т.д.)
openclaw onboard

# 6. Запуск
openclaw gateway start --foreground
```

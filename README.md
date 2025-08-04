# 🤖 Telegram AI Bot с Supabase

Современный Telegram бот с искусственным интеллектом, работающий на Vercel с базой данных Supabase.

## ✨ Возможности

- 🧠 **OpenAI GPT-4** интеграция
- 🔍 **Perplexity AI** для актуальной информации
- 💾 **Supabase** для хранения данных
- 💬 **Контекстные разговоры** с памятью
- 🎭 **Разные режимы общения** (ассистент, креативный, технический, дружелюбный)
- 🔄 **Переключение между AI провайдерами**
- ⚡ **Webhook на Vercel** для мгновенных ответов
- 📊 **Детальная статистика** использования
- 🗑️ **Управление историей** чатов

## 🚀 Быстрый старт

### 1. Создайте бота в Telegram
1. Найдите [@BotFather](https://t.me/BotFather) в Telegram
2. Отправьте `/newbot`
3. Следуйте инструкциям
4. Сохраните токен бота

### 2. Настройте Supabase
1. Создайте проект на [supabase.com](https://supabase.com)
2. Идите в **SQL Editor**
3. Выполните код из файла `supabase-schema.sql`
4. Скопируйте **Project URL** и **anon public key**

### 3. Получите API ключи
- **OpenAI**: [platform.openai.com](https://platform.openai.com/api-keys)
- **Perplexity**: [perplexity.ai/settings/api](https://www.perplexity.ai/settings/api)

### 4. Деплой на Vercel

#### Через GitHub:
1. **Fork** этот репозиторий
2. **Подключите** к Vercel
3. **Добавьте переменные окружения:**
   - `TELEGRAM_BOT_TOKEN` - ваш токен бота
   - `OPENAI_API_KEY` - ваш OpenAI ключ
   - `PERPLEXITY_API_KEY` - ваш ключ Perplexity API
   - `SUPABASE_URL` - URL вашего Supabase проекта
   - `SUPABASE_ANON_KEY` - публичный ключ Supabase

### 5. Настройте Webhook
После деплоя откройте:
\`\`\`
https://your-app.vercel.app/api/setup-webhook
\`\`\`

### 6. Проверьте статус
\`\`\`
https://your-app.vercel.app/api/status
\`\`\`

## 🎯 Использование

1. **Запустите бота** командой `/start`
2. **Выберите AI провайдер** (OpenAI или Perplexity)
3. **Задайте любой вопрос**
4. **Используйте кнопки** для управления:
   - 🧠/🔍 Переключение AI
   - 💭 Новый чат
   - 🎭 Режим общения
   - 📊 Статистика
   - ℹ️ Помощь

## 💾 База данных

### Структура таблиц:

**users** - информация о пользователях:
- `user_id` - ID пользователя Telegram
- `username`, `first_name`, `last_name` - данные пользователя
- `ai_provider` - текущий AI провайдер
- `system_prompt` - режим общения
- `temperature` - настройка креативности

**messages** - история сообщений:
- `user_id` - ID пользователя
- `message` - сообщение пользователя
- `response` - ответ AI
- `ai_provider` - какой AI использовался
- `created_at` - время сообщения

## 🔧 Конфигурация

### Переменные окружения:
- `TELEGRAM_BOT_TOKEN` - токен Telegram бота
- `OPENAI_API_KEY` - ключ OpenAI API
- `PERPLEXITY_API_KEY` - ключ Perplexity API
- `SUPABASE_URL` - URL Supabase проекта
- `SUPABASE_ANON_KEY` - публичный ключ Supabase

### Настройки AI:
- **OpenAI**: GPT-4o-mini (быстрая и экономичная)
- **Perplexity**: llama-3.1-sonar-small-128k-online
- **Температура**: 0.7 (баланс креативности)
- **Макс. токены**: 1000
- **Контекст**: 3 последних диалога из Supabase

## 📊 Статистика

Бот собирает детальную статистику:
- Общее количество сообщений
- Использование OpenAI vs Perplexity
- Первое и последнее сообщение
- Текущие настройки пользователя

## 🚨 Устранение неполадок

### Бот не отвечает:
1. Проверьте статус: `/api/status`
2. Проверьте переменные окружения в Vercel
3. Проверьте подключение к Supabase
4. Проверьте логи в Vercel Dashboard

### Ошибки Supabase:
1. Убедитесь что таблицы созданы
2. Проверьте RLS политики
3. Проверьте правильность URL и ключей

### Webhook не работает:
1. Переустановите: `/api/setup-webhook`
2. Проверьте URL приложения
3. Убедитесь что приложение доступно

## 🛠️ Разработка

\`\`\`bash
# Локальная разработка
npm install
vercel dev

# Тестирование с ngrok
ngrok http 3000
\`\`\`

## 📝 Лицензия

MIT License - используйте свободно!

---

**Сделано с ❤️ для сообщества разработчиков**

**Stack**: Vercel + Supabase + OpenAI + Perplexity + Telegram Bot API

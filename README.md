# 🏥 AI Medica Lab - Medical Test Generator

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fadrenolitik%2Fai-medica-lab&env=GOOGLE_API_KEY&envDescription=Google%20API%20key%20for%20Gemini%20AI&envLink=https://aistudio.google.com/app/apikey)

**AI Medica Lab** - интеллектуальный генератор медицинских тестов, который использует искусственный интеллект Google Gemini для создания 20 медицинских вопросов на основе загруженных PDF-документов.

🌐 **Живое демо**: https://aimedica-pdf-to-quiz-generator-9z6b-1e94h7red.vercel.app/

![AI Medica Lab Preview](https://images.unsplash.com/photo-1559757148-5c350d0d3c56?w=800&h=400&fit=crop&auto=format)

## ✨ Возможности

- 📄 **Загрузка PDF**: Поддержка медицинских PDF-файлов до 5MB
- 🤖 **ИИ генерация**: 20 медицинских вопросов с помощью Google Gemini
- 🎯 **Медицинский фокус**: Специализация на медицинской терминологии и концепциях
- 📱 **Адаптивный дизайн**: Работает на всех устройствах
- ⚡ **Быстрая генерация**: Прогресс-бар и моментальные результаты
- 📊 **Интерактивное тестирование**: Проверка знаний с результатами
- 🌙 **Темная тема**: Современный интерфейс с поддержкой темной темы

## 🚀 Быстрый старт

### 🔥 Развертывание одним кликом (Рекомендуется)

1. Нажмите кнопку **"Deploy with Vercel"** выше
2. Добавьте ваш Google API ключ в переменные окружения
3. Дождитесь завершения развертывания
4. Начинайте создавать медицинские тесты!

### 🛠️ Локальная разработка

#### Требования
- Node.js 18+ 
- npm или yarn
- Google API Key ([получить здесь](https://aistudio.google.com/app/apikey))

#### Установка

```bash
# Клонирование репозитория
git clone https://github.com/adrenolitik/ai-medica-lab.git
cd ai-medica-lab

# Установка зависимостей
npm install

# Настройка переменных окружения
cp .env.example .env.local
# Отредактируйте .env.local и добавьте ваш GOOGLE_API_KEY
```

#### Запуск

```bash
# Режим разработки
npm run dev

# Продакшн сборка
npm run build
npm start

# С PM2 (для продакшн)
npm install -g pm2
pm2 start ecosystem.config.js
```

Приложение будет доступно по адресу: `http://localhost:3000`

## 🏗️ Технические детали

### Стек технологий
- **Frontend**: Next.js 15, React 19, TypeScript
- **UI**: Tailwind CSS, Radix UI, Framer Motion
- **ИИ**: Google Gemini Pro (Vercel AI SDK)
- **Деплоймент**: Vercel, PM2
- **Валидация**: Zod

### Архитектура
```
ai-medica-lab/
├── app/                    # Next.js App Router
│   ├── (preview)/         # Главная страница
│   └── api/               # API routes
├── components/            # React компоненты
├── lib/                   # Утилиты и схемы
└── public/               # Статические файлы
```

## 🔧 Конфигурация

### Переменные окружения

```bash
# Обязательно
GOOGLE_API_KEY=your_google_api_key_here

# Опционально (для Vercel)
VERCEL_TOKEN=your_vercel_token
```

### Получение Google API ключа

1. Перейдите в [Google AI Studio](https://aistudio.google.com/app/apikey)
2. Создайте новый API ключ
3. Добавьте его в `.env.local` или переменные окружения Vercel

## 📋 Использование

1. **Загрузите PDF**: Перетащите медицинский PDF файл или выберите через браузер
2. **Генерация**: ИИ проанализирует документ и создаст 20 вопросов
3. **Тестирование**: Ответьте на вопросы в интерактивном режиме  
4. **Результаты**: Получите оценку и разбор ответов

## 🤝 Вклад в проект

Мы приветствуем вклад в развитие AI Medica Lab! 

```bash
# Fork репозиторий
git clone https://github.com/your-username/ai-medica-lab.git

# Создайте ветку для функционала
git checkout -b feature/amazing-feature

# Внесите изменения и коммит
git commit -m 'Add amazing feature'

# Push в ветку
git push origin feature/amazing-feature

# Создайте Pull Request
```

## 📄 Лицензия

Этот проект распространяется под лицензией MIT. См. файл [LICENSE](LICENSE) для подробностей.

## 🙏 Благодарности

- [Vercel](https://vercel.com) за отличную платформу развертывания
- [Google](https://ai.google.dev) за мощные возможности Gemini AI
- [Next.js](https://nextjs.org) за замечательный фреймворк
- Медицинскому сообществу за вдохновение

---

<div align="center">
  <strong>Создано с ❤️ для медицинского образования</strong>
  <br>
  <a href="https://aimedica-pdf-to-quiz-generator-9z6b-1e94h7red.vercel.app/">🚀 Попробовать демо</a> • 
  <a href="https://github.com/adrenolitik/ai-medica-lab/issues">🐛 Сообщить об ошибке</a> • 
  <a href="https://github.com/adrenolitik/ai-medica-lab/discussions">💬 Обсуждения</a>
</div>
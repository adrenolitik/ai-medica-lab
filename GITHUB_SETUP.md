# 🚀 Как создать новый GitHub репозиторий для AI Medica Lab

## Быстрая настройка (5 минут)

### Шаг 1: Создание репозитория на GitHub

1. Перейдите на [GitHub.com](https://github.com) и войдите в аккаунт
2. Нажмите зеленую кнопку **"New"** или перейдите на https://github.com/new
3. Заполните данные репозитория:
   - **Repository name**: `ai-medica-lab`
   - **Description**: `🏥 AI Medica Lab - Generate 20 medical test questions from PDF files using AI`
   - **Visibility**: Public (рекомендуется)
   - **НЕ инициализируйте** с README, .gitignore или лицензией (у нас уже есть)

4. Нажмите **"Create repository"**

### Шаг 2: Загрузка кода

На странице нового репозитория выберите "uploading an existing file" или используйте командную строку:

#### Вариант A: Через веб-интерфейс
1. Нажмите **"uploading an existing file"**
2. Перетащите все файлы из папки `ai-medica-lab/` 
3. Напишите commit message: "🏥 Initial commit: AI Medica Lab"
4. Нажмите **"Commit new files"**

#### Вариант B: Через командную строку
```bash
cd /path/to/ai-medica-lab
git remote add origin https://github.com/ВАШ-USERNAME/ai-medica-lab.git
git branch -M main
git push -u origin main
```

### Шаг 3: Настройка развертывания

1. Перейдите на [Vercel.com](https://vercel.com)
2. Нажмите **"New Project"**
3. Импортируйте ваш новый репозиторий `ai-medica-lab`
4. Добавьте переменную окружения:
   - **Name**: `GOOGLE_API_KEY`
   - **Value**: Ваш Google API ключ
5. Нажмите **"Deploy"**

### Шаг 4: Обновление URL (после развертывания)

После развертывания на Vercel обновите URL в файлах:

1. `app/(preview)/layout.tsx` - строка 10 (metadataBase)
2. `README.md` - строка 7 (ссылка на демо)
3. `package.json` - строка 6 (homepage)

Замените `https://aimedica-pdf-to-quiz-generator-9z6b-1e94h7red.vercel.app/` на ваш новый Vercel URL.

## 🎉 Готово!

Ваш AI Medica Lab теперь:
- ✅ Размещен на GitHub
- ✅ Развернут на Vercel  
- ✅ Готов к использованию
- ✅ Имеет автоматические обновления

## 🔧 Дополнительные настройки

### Включение автоматического развертывания
Vercel автоматически переразвертывает при push в main ветку.

### Настройка домена (опционально)
В настройках проекта Vercel можете добавить собственный домен.

### Включение аналитики (опционально)
Добавьте Vercel Analytics в настройках проекта для отслеживания посещений.

---

**Нужна помощь?** Создайте Issue в репозитории или обратитесь к документации GitHub и Vercel.
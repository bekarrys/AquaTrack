# 🌊 AquaTrack

ИИ-ассистент по экономии воды для Казахстана. Гибридная архитектура: Flutter + React + Node.js API.

## 🏗️ Архитектура

Проект состоит из четырёх компонентов:

1. **Flutter App** (`lib/`) — Кроссплатформенное приложение (Web, Windows, Android, iOS)
2. **React Frontend** (`frontend/`) — Веб-интерфейс (Vite + MUI)
3. **Node.js API** (`backend/`) — REST API с Google Gemini AI
4. **MCP Server** (`mcp-server/`) — Интеграция с Model Context Protocol

## 📱 Функции

- 🔐 **Система аутентификации** — JWT вход, сохранение сессии
- 📊 Ввод данных о потреблении воды
- 📈 Графики потребления (LineChart, BarChart)
- 💡 **ИИ-рекомендации** — Google Gemini для персонализированных советов
- 🚽 **Pee Logs** — Трекинг мочеиспусканий для анализа здоровья
- 🏆 **ИИ-достижения** — Неделя в норме, эконом 1000л+, мастер экономии
- 📅 **Прогресс за сегодня** — Визуальный индикатор нормы
- 🌙 Тёмная тема (премиум дизайн)
- 🌍 Выбор региона Казахстана
- 💬 **AI Chat** — Разговор с гидратационным тренером

## 🚀 Быстрый старт

### 1. Flutter приложение

```bash
cd C:\Users\asus\OneDrive\Desktop\AquaTrack
C:\flutter\bin\flutter pub get
C:\flutter\bin\dart run build_runner build --delete-conflicting-outputs
C:\flutter\bin\flutter run -d chrome
```

### 2. React Frontend

```bash
cd frontend
npm install
npm run dev
```

**Frontend:** http://localhost:5173

### 3. Node.js бэкенд

```bash
cd backend
npm install
# Скопируйте .env.example в .env и настройте переменные
cp .env.example .env
# Запустите сервер
npm run dev
```

**API Docs:** http://localhost:3000/api-docs

**База данных:** SQLite (создаётся автоматически в `./data/aquatrack.db`)

### 3. MCP сервер

```bash
cd mcp-server
npm install
npm start
```

## 📁 Структура проекта

```
AquaTrack/
├── lib/                           # Flutter приложение
│   ├── main.dart
│   ├── data/
│   └── presentation/
├── frontend/                      # React приложение
│   ├── src/
│   │   ├── api/                  # API клиент
│   │   ├── components/           # UI компоненты
│   │   ├── context/              # React контексты
│   │   ├── screens/              # Экраны приложения
│   │   └── App.jsx
│   ├── .env
│   └── package.json
├── backend/                       # Node.js API
│   ├── src/
│   │   ├── models/               # Sequelize модели
│   │   │   ├── User.js
│   │   │   ├── WaterRecord.js
│   │   │   └── PeeLog.js
│   │   ├── routes/               # API роуты
│   │   ├── middleware/
│   │   ├── services/
│   │   ├── config/               # Конфигурация БД
│   │   ├── db/                   # Инициализация SQLite
│   │   └── app.js
│   ├── data/                     # SQLite база данных
│   ├── .env
│   └── package.json
├── mcp-server/                    # MCP интеграция
│   ├── index.js
│   └── package.json
├── test/
└── README.md
```

## 🤖 AI Интеграция

### Gemini AI Setup

1. Получите API ключ: https://makersuite.google.com/app/apikey
2. Добавьте в `backend/.env`:
   ```env
   GEMINI_API_KEY=your_api_key_here
   ```

### AI возможности

- **Персонализированные советы** — На основе потребления vs цель
- **Анализ месяца** — Распознавание паттернов
- **Health Tips** — Советы по цвету/количеству
- **Chat Coach** — Ответы на вопросы о гидратации

## 🛡️ Безопасность

- Helmet HTTP headers
- CORS whitelist
- Rate limiting (AI, auth)
- Input validation (Joi)
- MongoDB sanitization
- JWT hardening
- Prompt injection protection

## 📊 API Endpoints

### Authentication
- `POST /api/auth/register` — Регистрация
- `POST /api/auth/login` — Вход
- `GET /api/auth/me` — Текущий пользователь

### Water Records
- `GET /api/water-records` — Записи
- `POST /api/water-records` — Добавить
- `GET /api/water-records/today` — Сегодня
- `GET /api/water-records/stats/weekly` — Статистика недели

### Pee Logs
- `GET /api/peelogs` — Записи
- `POST /api/peelogs` — Добавить
- `GET /api/peelogs/stats` — Статистика

### AI
- `GET /api/ai/insight` — Инсайт дня
- `POST /api/ai/chat` — Чат с AI
- `GET /api/ai/monthly-analysis/:year/:month` — Анализ месяца
- `POST /api/ai/health-tip` — Совет по pee log

## 🧪 Тестирование

### Flutter
```bash
C:\flutter\bin\flutter test
```

### Backend
```bash
cd backend
npm run lint
npm test
```

### MCP
```bash
cd mcp-server
node --check index.js
```

## 📦 Зависимости

### Flutter
- `flutter_riverpod` — State management
- `hive` — Локальное хранилище
- `fl_chart` — Графики
- `intl` — Интернационализация

### Backend
- `express` — Web framework
- `sequelize` — SQLite ORM
- `sqlite3` — Database driver
- `@google/generative-ai` — Gemini AI
- `jsonwebtoken` — JWT auth
- `helmet` — Security headers
- `joi` — Validation

## 🌐 Деплой

### Backend (Render/Railway)
1. Подключить GitHub
2. Установить переменные окружения:
   - `SQLITE_STORAGE` (опционально)
   - `JWT_SECRET` (64+ символов)
   - `GEMINI_API_KEY`
3. Deploy

**Примечание:** Для production рассмотрите PostgreSQL вместо SQLite

### Flutter (Netlify)
```bash
flutter build web
netlify deploy --prod --dir=build/web
```

## 📝 MCP Tools

- `validate_project_structure` — Проверка файлов
- `check_backend_status` — Статус бэкенда
- `list_project_files` — Список файлов
- `get_ai_insight` — AI рекомендация
- `add_water_entry` — Добавить воду
- `set_region` — Установить регион

## ⚠️ Важно

1. **Не коммитьте `.env`** — Содержит API ключи
2. **Смените JWT_SECRET** — Используйте случайную строку
3. **SQLite база** — Файл `./data/aquatrack.db` создаётся автоматически
4. **Для production** — Рассмотрите PostgreSQL для масштабируемости

## 📄 License

MIT

## 👥 Команда

AquaTrack Team — ИИ для экономии воды в Казахстане

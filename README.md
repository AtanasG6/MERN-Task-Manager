# MERN Stack Task Manager

Full-stack приложение за управление на задачи (Task Manager), изградено с MongoDB, Express, React и Node.js.

## Функционалности

- Създаване на нови задачи
- Преглед на всички задачи
- Маркиране на задачи като завършени
- Изтриване на задачи
- Реално-време CRUD операции
- Responsive дизайн

## Технологии

### Backend
- Node.js
- Express.js
- MongoDB Atlas
- Mongoose
- dotenv
- CORS

### Frontend
- React
- Axios
- CSS3

## Инсталация и Стартиране

### Предварителни изисквания
- Node.js (v14 или по-нова версия)
- npm или yarn
- MongoDB Atlas акаунт

### Стъпки за инсталация

1. Клонирай repository-то:
```bash
git clone https://github.com/AtanasG6/MERN-Task-Manager.git
cd MERN-Task-Manager
```

2. Инсталирай backend dependencies:
```bash
npm install
```

3. Инсталирай frontend dependencies:
```bash
cd frontend
npm install
cd ..
```

4. Създай `.env` файл в root директорията с следните променливи:
```env
MONGODB_URI=your_mongodb_connection_string
PORT=5000
```

5. Стартирай backend сървъра:
```bash
npm run dev
```

6. В нов терминал, стартирай React приложението:
```bash
npm run client
```

7. Отвори браузър на `http://localhost:3000`

## API Endpoints

### Tasks
- `GET /api/tasks` - Вземи всички задачи
- `GET /api/tasks/:id` - Вземи конкретна задача
- `POST /api/tasks` - Създай нова задача
- `PUT /api/tasks/:id` - Обнови задача
- `DELETE /api/tasks/:id` - Изтрий задача

### Postman колекция
Импортирай `MERN-Task-Manager.postman_collection.json` в Postman за лесно тестване на API endpoints.

## Структура на проекта

```
MERN-App/
├── backend/
│   ├── config/
│   │   └── db.js
│   ├── controllers/
│   │   └── taskController.js
│   ├── models/
│   │   └── Task.js
│   ├── routes/
│   │   └── taskRoutes.js
│   └── server.js
├── frontend/
│   ├── public/
│   ├── src/
│   │   ├── App.js
│   │   ├── App.css
│   │   └── index.js
│   └── package.json
├── .env
├── .gitignore
├── package.json
├── README.md
└── MERN-Task-Manager.postman_collection.json
```

## Scripts

- `npm start` - Стартира backend сървъра
- `npm run dev` - Стартира backend с nodemon (hot reload)
- `npm run client` - Стартира React frontend
- `npm run dev:all` - Стартира и backend, и frontend едновременно (изисква concurrently)

## License

MIT

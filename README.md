# Task Reminder

Create tasks, mark them complete and check upcoming or overdue reminders. The React client calls an Express API backed by MongoDB. The server schedules reminder checks with node-cron, stores notifications and supports Socket.IO connections and optional email delivery.

## Run the task app

Use Node.js 22.12+, npm and local MongoDB. Only `backend/` and `frontend/` are needed. The other folders contain separate exercises.

From the root, run each block in its own terminal.

```sh
cd backend && npm ci
cp -n .env.example .env
# Set a fresh random JWT_SECRET in backend/.env.
npm run dev
```

```sh
cd frontend && npm ci
cp -n .env.example .env
npm run dev
```

Open [localhost:5173](http://localhost:5173). The client expects the API and socket server on port 5004. Set SMTP values only for email delivery.

## [API](backend/src/routes)

| Method | Path | Action |
| --- | --- | --- |
| POST | `/api/auth/register`, `/api/auth/login` | Create an account or sign in |
| GET, POST | `/api/tasks` | List or create tasks |
| PUT | `/api/tasks/:id/complete` | Complete a task |
| GET | `/api/notifications/unread-count` | Count unread notifications |

Task and notification endpoints require authentication.

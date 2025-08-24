# Insyd Notifications – Backend (Node + Express + Socket.IO)

## Quick Start (Local)

```bash
cp .env.example .env
# set MONGODB_URI as needed
npm install
npm start
```

- Health: `GET /health`
- Base URL (local): `http://localhost:4000`

## API

- `POST /api/events`
- `GET /api/notifications?userId=...&limit=50`
- `POST /api/notifications/mark-read`

## Socket.IO
Connect with `userId`:
```js
io('http://localhost:4000', { query: { userId: 'user-b' } })
```

## Deploy
- Render/Heroku. Set `MONGODB_URI` env var.
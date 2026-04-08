# test01-backend

frist test example backend in nest js

## Running locally

```bash
npm install
npm run start:dev
```

## API Docs (Swagger)

```
http://localhost:3004/docs
```

## Endpoints

- `GET /api/health` — Health check (Terminus)
- `GET /api/items` — List items
- `POST /api/items` — Create item (`{ "name": "..." }`)

## Docker

```bash
docker build -t test01-backend .
docker run -p 3004:3004 test01-backend
```

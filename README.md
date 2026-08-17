# Plain Backend

Express + MongoDB backend with full CRUD for an `Item` resource.

## Folder structure

```
backend/
├── config/db.js          # MongoDB connection
├── controllers/          # Route logic
├── middleware/           # Error handling
├── models/               # Mongoose schemas
├── routes/               # API routes
├── server.js             # Entry point
└── package.json
```

## Setup

1. Install dependencies:

```bash
cd backend
npm install
```

2. Copy environment file and set your MongoDB URI:

```bash
cp .env.example .env
```

Use a local MongoDB URI or [MongoDB Atlas](https://www.mongodb.com/cloud/atlas) connection string in `.env`.

3. Start the server:

```bash
npm run dev
```

Server runs at `http://localhost:5000`.

## API endpoints

| Method | Endpoint        | Description   |
|--------|-----------------|---------------|
| GET    | `/api/items`    | Get all items |
| GET    | `/api/items/:id`| Get one item  |
| POST   | `/api/items`    | Create item   |
| PUT    | `/api/items/:id`| Update item   |
| DELETE | `/api/items/:id`| Delete item   |

## Example requests

**Create item**

```bash
curl -X POST http://localhost:5000/api/items \
  -H "Content-Type: application/json" \
  -d '{"name":"Laptop","description":"Gaming laptop","price":999.99}'
```

**Get all items**

```bash
curl http://localhost:5000/api/items
```

**Update item**

```bash
curl -X PUT http://localhost:5000/api/items/ITEM_ID \
  -H "Content-Type: application/json" \
  -d '{"price":899.99}'
```

**Delete item**

```bash
curl -X DELETE http://localhost:5000/api/items/ITEM_ID
```

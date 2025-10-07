MEVN CRUD — Simple Project

A minimal MEVN (MongoDB + Express + Vue 3 + Node) CRUD example.
This repository contains two parts:

backend/ — Express + Mongoose API (simple server.js)

client/ — Vite + Vue 3 frontend (single-page CRUD)

This README explains how to run both locally, environment variables, endpoints, and quick troubleshooting.

Table of contents

Prerequisites

Repo structure

Backend — setup & run

Frontend — setup & run

Environment variables

API endpoints

Quick curl examples

Troubleshooting

Next improvements

License

Prerequisites

Node.js (v14+ recommended) and npm

MongoDB running locally (mongodb://127.0.0.1:27017) or MongoDB Atlas account

Basic terminal / code editor (VS Code recommended)

Repo structure
mevn-project/
├─ backend/
│  ├─ server.js
│  ├─ package.json
│  └─ models/Item.js
└─ client/
   ├─ package.json
   ├─ vite.config.js
   ├─ index.html
   ├─ .env
   └─ src/
      ├─ main.js
      ├─ style.css
      ├─ App.vue
      └─ components/
         ├─ ItemForm.vue
         └─ ItemList.vue

Backend — setup & run

Open a terminal and go to the backend folder:

cd mevn-project/backend


Install dependencies:

npm install


Configure (optional): Edit .env (or edit server.js) to change MongoDB URI or port. Typical .env:

PORT=4000
MONGODB_URI=mongodb://127.0.0.1:27017/mevn_simple


Start server:

# dev with nodemon (if devDependency installed)
npx nodemon server.js
# or plain
node server.js


The server listens by default at http://localhost:4000 and exposes API under /api/items.

Frontend — setup & run

Open a new terminal and go to the client folder:

cd mevn-project/client


Install dependencies:

npm install


Configure API base (if needed): Open .env and set:

VITE_API=http://localhost:4000/api


Start dev server:

npm run dev


Open the printed Vite URL (usually http://localhost:5173) in your browser.

Environment variables

Backend:

PORT — port for Express (default 4000)

MONGODB_URI — connection string for MongoDB

Frontend:

VITE_API — base API URL used by the client (e.g. http://localhost:4000/api)

After changing .env files, restart the servers.

API endpoints

All endpoints are relative to http://localhost:4000/api (change if your server uses a different host/port).

GET /items — list all items

GET /items/:id — get single item

POST /items — create item

body: { "title": "text", "description": "text", "completed": false }

PUT /items/:id — update item (partial or full)

DELETE /items/:id — delete item

Responses are JSON. The Item model has fields: _id, title, description, completed, createdAt, updatedAt (timestamps if enabled).

Quick curl examples

List:

curl http://localhost:4000/api/items


Create:

curl -X POST http://localhost:4000/api/items \
  -H "Content-Type: application/json" \
  -d '{"title":"Buy milk","description":"2 liters"}'


Update:

curl -X PUT http://localhost:4000/api/items/<ID> \
  -H "Content-Type: application/json" \
  -d '{"completed":true}'


Delete:

curl -X DELETE http://localhost:4000/api/items/<ID>

Troubleshooting

CORS errors in browser
Make sure the backend uses cors() (the provided server.js enables it).

Frontend can't reach backend
Check VITE_API in client/.env. Ensure backend is running and PORT matches.

MongoDB connection errors

If local MongoDB: ensure the service is running (sudo systemctl start mongod on Linux or run MongoDB via Docker).

If using Atlas: whitelist your IP (or allow 0.0.0.0/0 for testing) and use the full Atlas connection string.

Vite env changes not applied
Restart npm run dev after editing .env because Vite loads env vars at start.

Next / optional improvements

Replace fetch with Axios for better error handling.

Add form validation (e.g., Vuelidate or simple checks).

Add Vue Router + Pinia for more structure.

Add authentication (JWT) and protect routes.

Add unit tests and CI/CD.

Deploy backend (Render/Heroku) and frontend (Vercel/Netlify).

License

MIT — use, modify, and share.


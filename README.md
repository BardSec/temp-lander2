# Portfolio

A small self-hosted portfolio site. The public page shows a grid of project cards, each with a thumbnail, description, and optional "Live Demo" and "Blog Post" links. A password-protected admin page lets you add, edit, and remove projects without touching code.

## Features

- Public project grid at `/`, newest first
- Admin panel at `/admin`:
  - Username/password login (bcrypt-hashed, JWT session valid for 24 hours, stored in the browser)
  - Add, edit, and delete projects
  - Thumbnail upload (images only, 10 MB limit), with old thumbnails removed when replaced or deleted
  - Change the admin password (minimum 8 characters)
- The admin account is created on first run from environment variables
- SQLite database and uploads stored in Docker volumes

## Tech stack

- Node.js 20, Express 4
- better-sqlite3, bcryptjs, jsonwebtoken, multer
- Plain HTML, CSS, and JavaScript (no build step)
- Docker / Docker Compose

## Running

### Docker

Edit the environment values in `docker-compose.yml` first (the ones there are placeholders), then:

```bash
docker compose up -d --build
```

The site runs on `http://localhost:3000`, and the admin panel is at `/admin`.

### Local

```bash
npm install
ADMIN_PASSWORD=... JWT_SECRET=... npm start     # or: npm run dev (auto-restart on changes)
```

## Environment variables

| Variable | Purpose |
|---|---|
| `ADMIN_USERNAME` | Admin username, used only when the admin account is first created |
| `ADMIN_PASSWORD` | Initial admin password, used only on first run. Change it later from the admin panel |
| `JWT_SECRET` | Secret used to sign admin session tokens. Set a long random value |
| `PORT` | Port to listen on (default 3000) |

The server falls back to insecure defaults if `ADMIN_PASSWORD` or `JWT_SECRET` aren't set, so always set them for a real deployment. Changing `ADMIN_PASSWORD` after the first run has no effect, because the account already exists in the database.

## API

| Method | Path | Auth | Description |
|---|---|---|---|
| GET | `/api/projects` | none | List projects |
| POST | `/api/auth/login` | none | Returns a JWT |
| POST | `/api/projects` | Bearer | Create a project (multipart, optional `thumbnail`) |
| PUT | `/api/projects/:id` | Bearer | Update a project |
| DELETE | `/api/projects/:id` | Bearer | Delete a project |
| PUT | `/api/auth/password` | Bearer | Change the admin password |

## Project structure

```
server.js            Express server, SQLite schema, auth, API routes
public/
  index.html         Public portfolio page
  admin.html         Admin panel
  js/main.js         Renders the project grid
  js/admin.js        Admin login, CRUD, and modals
  css/styles.css
data/                SQLite database (created at runtime, gitignored)
uploads/             Uploaded thumbnails (created at runtime, gitignored)
```

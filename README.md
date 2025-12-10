# Personal Website - Phase 2 (React + Vite + Express)

Overview: This repo contains a Vite + React frontend and a minimal Express + SQLite backend to satisfy Phase 2 requirements.

Quick setup (Windows PowerShell):

1. Install dependencies for frontend and backend

```powershell
# in project root
npm install
# install server deps
cd server; npm install; cd ..
```

2. Start backend and frontend (in two terminals)

```powershell
# Terminal 1: start backend
cd server; npm start
# Terminal 2: start frontend
cd "c:\Users\97798\Desktop\React project phase 2 madan assignment"; npm run dev
```

3. Open `http://localhost:5173` in your browser (Vite default).

Notes and project features:
- Uses React Router for navigation (`/`, `/gallery`, `/blog`, `/contact`).
- Reusable components: `Button`, `Card`, `Navbar` (used across pages).
- Interactive components: `ContactForm`, `ImageUploader` (stateful and make API calls).
- Backend endpoints in `server/index.js` for posts, images, comments, and contact messages.
- Database schema in `server/schema.sql` with tables: `users`, `posts`, `images`, `comments`, `tags`, `post_tags`, and `contacts` (contacts stores form submissions).

Database diagram (draw.io): `db.drawio` is included. Open it in draw.io (diagrams.net) and export a PNG for your submission.

Git:
- Use `git add .` and `git commit -m "Phase2: scaffold"` regularly. The assignment submission should be a GitHub repo link.

If you'd like, I can:
- Run the app locally here (if you want me to run tests/start servers),
- Add sample seed data, or
- Generate an export PNG for the draw.io diagram (I can provide the draw.io XML so you can export locally).

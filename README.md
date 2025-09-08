Local full-stack demo: React (Vite) frontend + Express backend with JWT authentication.
- backend/  — Express server (register, login, dashboard)
- frontend/ — Vite + React app (Login, Register, Dashboard)
\`\`\`
cd backend
node server.js
\`\`\`

(ensure Node >= 20.19 is active via nvm)
\`\`\`
cd frontend
npm install
npm run dev
\`\`\`
## Notes
- JWT secret is stored in server.js for demo. Move to .env in production.
- Users are stored in-memory (demo). For persistence, integrate a DB.


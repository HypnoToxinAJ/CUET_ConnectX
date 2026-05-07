# CUET ConnectX 🚀

CUET ConnectX is a student-focused campus platform connecting students with jobs, scholarships, community discussions, and campus resources. This repository contains the backend API and the React frontend for the application. 🎓💬

---

## Table of Contents 📚

- **Project**: Overview and goals 🧭
- **Features**: What the app provides ✅
- **Architecture**: Repo structure and high-level design 🏗️
- **Tech Stack**: Main technologies used 🛠️
- **Local Setup**: How to run backend and frontend locally ▶️
- **Environment Variables**: Required `.env` keys 🔐
- **Seeding & Scripts**: Useful npm scripts ⚙️
- **Deployment**: Recommendations ☁️
- **Contributing**: How to help 🤝
- **License & Contact**: Legal and contact info 📮

---

## Project ✨

CUET ConnectX helps CUET students discover job postings, scholarships, participate in a community forum, and manage user profiles. It is split into two main parts:

- `cuet-connectx-backend` — Node.js/Express REST API, database models, authentication, media upload and email utilities. 🧩
- `cuet-connectx-frontend` — React + Vite single-page application with Tailwind for styling. 🎨

## Features ✅

- 🔐 User authentication (email/password) with JWT
- 👤 Profile pages and member profiles
- 💼 Jobs & Scholarships listing and seeding utilities
- 💬 Community posts and member interaction
- 🛡️ Admin portal for management tasks
- ✉️ Email verification & password reset flows
- 🖼️ Cloudinary media uploads for avatars/posts

## Architecture 🏛️

Repository layout (top-level):

- `cuet-connectx-backend/` — API server, `server.js`, routes, controllers, models, middleware, `package.json`. 📂
- `cuet-connectx-frontend/` — React app built with Vite and Tailwind, `src/` contains components and pages. 📁

See these folders in the repo for implementation details:

- [cuet-connectx-backend](cuet-connectx-backend) 🔍
- [cuet-connectx-frontend](cuet-connectx-frontend) 🔍

## Tech Stack 🧰

- Backend: Node.js (>=18), Express, Mongoose (MongoDB), `bcryptjs`, `jsonwebtoken`, `multer`, Cloudinary, Nodemailer
- Frontend: React (v19), Vite, React Router, Tailwind CSS
- Dev tooling: Nodemon (backend), Vite (frontend), `gh-pages` (frontend deploy)

## Local Setup 🖥️

Prerequisites:

- Node.js >= 18
- MongoDB (local or hosted)
- (Optional) Cloudinary account for media uploads

Backend (API):

```bash
cd CUET-ConnectX\cuet-connectx-backend
npm install
# create .env from .env.example or set env vars
npm run dev   # runs nodemon server.js for development
```

Frontend (web app):

```bash
cd CUET-ConnectX\cuet-connectx-frontend
npm install
npm run dev   # start Vite dev server
```

Open `http://localhost:5173` (Vite default) for the frontend and the backend port shown in your `.env` for the API.

## Environment Variables 🔑

Create a `.env` file in `cuet-connectx-backend` with at least the following keys (names below are common names used by the project):

- `PORT` — API port (e.g., 5000)
- `MONGO_URI` — MongoDB connection string
- `JWT_SECRET` — secret for signing JWTs
- `CLIENT_URL` — frontend origin (for CORS and email links)
- `CLOUDINARY_CLOUD_NAME`, `CLOUDINARY_API_KEY`, `CLOUDINARY_API_SECRET` — for image uploads
- `EMAIL_USER`, `EMAIL_PASS` — SMTP user and password for sending emails

Frontend environment (optional):

- `VITE_API_URL` — base URL of the backend API (used by the frontend to call the API)

## Seeding & Useful Scripts ⚙️

Backend `package.json` provides a few helpful scripts (run from `cuet-connectx-backend`):

- `npm run dev` — start dev server with `nodemon`
- `npm start` — start production server with `node server.js`
- `npm run seed-all` — run all seeding scripts (admin, jobs, scholarships)
- `npm run seed-admin` — create seed admin user
- `npm run seed-jobs`, `npm run seed-scholarships` — populate sample data

Frontend `package.json` scripts (in `cuet-connectx-frontend`):

- `npm run dev` — start Vite dev server
- `npm run build` — build production assets
- `npm run preview` — preview production build locally
- `npm run deploy` — build and deploy to GitHub Pages (uses `gh-pages`)

## Deployment ☁️

- Backend: Host on services like Render, Railway, Heroku, DigitalOcean, or a VPS. Ensure environment variables and MongoDB URI are configured. Use process managers (PM2) or containerization for production.
- Frontend: Vercel, Netlify, or GitHub Pages (project already includes a `deploy` script for gh-pages). If deployed separately, set `VITE_API_URL` to the backend URL.

## Contributing 🤝

Contributions are welcome. Suggested workflow:

1. Fork the repository
2. Create a feature branch: `git checkout -b feat/my-feature`
3. Implement changes and add tests where applicable
4. Open a pull request with a clear description

Please follow existing code style and run the linters/build steps before submitting.

## Troubleshooting 🛠️

- If the frontend cannot reach the API, verify `VITE_API_URL` and CORS settings on the backend.
- Check logs (`server.js` output) for authentication or database errors.

## License & Contact 📬

This project does not include a license in the repo by default — add a `LICENSE` file if you want to set an explicit license. For questions or to report issues, please open an issue in the repository.
---

Created for the CUET ConnectX project — a campus network bringing students, opportunities, and community together.

# 🏥 Hospital Token Management

A lightweight queue management system for hospital OPDs — built for both 
staff and patients.

🔗 **Live:** [hospital-management-red-six.vercel.app](https://hospital-management-red-six.vercel.app)

---

## What it does

**For hospital staff** (`/login`)
- Log in to the staff dashboard
- Manage doctors and their availability
- Issue tokens to patients and manage the queue

**For patients** (`/patient`)
- Enter the unique code received at registration
- View current token number and estimated visit time in real time

---

## Tech Stack

| Layer | Tech |
|-------|------|
| Frontend | Next.js · TypeScript · Tailwind CSS |
| Infrastructure | Docker · docker-compose |
| Deployment | Vercel |

---

## Running locally

```bash
git clone https://github.com/narayannikhil/Hospital-Management
cd Hospital-Management
cp .env.example .env
docker-compose up
```

App runs at `http://localhost:3000`

---

## Project Structure

```
src/        → Next.js app source
docs/       → Documentation
scripts/    → Utility scripts
ui_images/  → UI screenshots
```

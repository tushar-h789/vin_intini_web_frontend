# MindUnite

A social web application for professional and community connections, with a focus on psychology and neuroscience.

[Live demo](https://vin-intini-web-frontend.vercel.app/)

## Features

- **Profiles and networks:** User profiles, posts, comments, connections, followers, and connection requests.
- **Groups and messaging:** Community groups, invitations, messages, and notifications.
- **Academic and professional resources:** Psychology and neuroscience network pages and an academic directory.
- **Jobs and recruiting:** Browse, save, and apply for jobs; recruiters can post jobs and review applicants.
- **Accounts and administration:** Registration, onboarding, email verification, two-factor authentication, account recovery, subscriptions, and an admin dashboard.

## Tech stack

Radix UI · Redux Toolkit · Stripe · Axios · Leaflet · Next.js · React · React Hook Form · Recharts · Socket.IO · Swiper · Zod · Tailwind CSS · TypeScript

## Getting started

```bash
git clone https://github.com/tushar-h789/vin_intini_web_frontend.git
cd vin_intini_web_frontend
npm install
cp example.env.local .env.local
npm run dev
```

Fill in the required variables in `.env.local` before running the application.

## Environment Variables

Copy `example.env.local` to `.env.local` and configure:

| Variable |
| --- |
| `NEXT_PUBLIC_API_BASE_URL` |
| `NEXT_PUBLIC_PUSHER_APP_KEY` |
| `NEXT_PUBLIC_PUSHER_APP_CLUSTER` |

## Available Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the development server |
| `npm run build` | Create a production build |
| `npm start` | Start the production server |
| `npm run lint` | Run ESLint |

## Project Structure

```text
vin_intini_web_frontend/
├── app/  # Next.js App Router pages and layouts
├── components/  # Reusable UI components
├── config/  # Application configuration
├── feature/  # Feature-specific functionality
├── helper/  # Helper functions
├── hooks/  # Custom React hooks
├── lib/  # Shared utilities and libraries
├── public/  # Static assets
├── service/  # API and application services
├── src/  # Application source code
└── types/  # Shared TypeScript types
```

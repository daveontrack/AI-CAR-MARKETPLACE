<div align="center">

# 🚗 AI Car Marketplace

<!-- Animated typing banner -->
<img src="https://readme-typing-svg.demolab.com?font=Fira+Code&size=22&pause=1000&color=2563EB&center=true&vCenter=true&width=600&lines=Find+your+dream+car+with+AI;Smart+search+by+photo;Book+a+test+drive+in+seconds" alt="Typing SVG" />

<br/>

<!-- Badges -->
![Next.js](https://img.shields.io/badge/Next.js-15-black?logo=next.js)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-6-2D3748?logo=prisma)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-Supabase-336791?logo=postgresql&logoColor=white)
![Clerk](https://img.shields.io/badge/Auth-Clerk-6C47FF?logo=clerk&logoColor=white)
![Gemini](https://img.shields.io/badge/AI-Gemini-4285F4?logo=google&logoColor=white)
![Tailwind](https://img.shields.io/badge/Style-Tailwind-38B2AC?logo=tailwindcss&logoColor=white)

<br/>

**A full-stack car marketplace with AI image search, smart listings, and test-drive booking.**

[Features](#-features) · [Tech Stack](#-tech-stack) · [Getting Started](#-getting-started) · [Environment](#-environment-variables) · [Structure](#-project-structure)

</div>

> **About:** A full-stack car marketplace with AI image search, smart listings, and test-drive booking. Built with Next.js 15, Prisma, Supabase, Clerk, and Google Gemini.

**Topics:** `nextjs` `react` `prisma` `postgresql` `supabase` `clerk` `tailwindcss` `gemini-ai` `car-marketplace` `shadcn-ui`

---

## ✨ Features

### For buyers
- 🚘 Browse all available cars with pagination
- 🔎 Filter by make, body type, fuel type, transmission, and price
- 🔍 Search by keyword (make, model, description)
- ↕️ Sort by newest, price low-to-high, or price high-to-low
- 📸 AI image search — upload a photo to find similar cars
- ❤️ Save and unsave cars to a personal wishlist
- 📅 Book a test drive for a chosen date and time
- 📍 See dealership info and working hours

### For admins
- ➕ Add a new car with an AI-filled form and image uploads
- 🏷️ Edit car status (available, unavailable, sold) and featured flag
- 🗑️ Delete a car and its images from storage
- 📋 View and manage test-drive bookings
- ⚙️ Configure dealership info and working hours

### Platform
- 🔐 Authentication and roles (user / admin) via Clerk
- 🗄️ Database with Prisma and PostgreSQL
- ☁️ Image storage with Supabase
- 🎨 Responsive UI with Tailwind CSS and Shadcn UI
- 🔔 Toast notifications for user feedback
- 🛡️ Rate limiting on the AI search endpoint with ArcJet

---

## 🧱 Tech Stack

| Layer | Technology |
|---|---|
| Framework | Next.js 15 (App Router, Turbopack) |
| UI | React 19, Tailwind CSS, Shadcn UI, Radix UI |
| Database | PostgreSQL via Prisma |
| Auth | Clerk |
| Storage | Supabase |
| AI | Google Gemini (`gemini-1.5-flash`) |
| Rate limiting | ArcJet |
| Forms | React Hook Form + Zod |

---

## 🏗️ Architecture

```mermaid
flowchart LR
    U[User / Admin] --> N[Next.js App]
    N --> C[Clerk Auth]
    N --> P[Prisma]
    P --> DB[(PostgreSQL)]
    N --> S[Supabase Storage]
    N --> G[Google Gemini AI]
    N --> A[ArcJet Rate Limit]
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18 or newer
- npm
- A PostgreSQL database (Supabase recommended)
- Accounts for Clerk, Supabase, Google Gemini, and ArcJet

### Install

```bash
git clone https://github.com/daveontrack/AI-CAR-MARKETPLACE.git
cd AI-CAR-MARKETPLACE
npm install --legacy-peer-deps
```

### Environment variables

Create a `.env` file in the project root and fill in the values:

```env
DATABASE_URL=
DIRECT_URL=

NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
NEXT_PUBLIC_CLERK_AFTER_SIGN_IN_URL=/onboarding
NEXT_PUBLIC_CLERK_AFTER_SIGN_UP_URL=/onboarding

GEMINI_API_KEY=

ARCJET_KEY=
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
```

### Run the app

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build for production

```bash
npm run build
npm run start
```

---

## 📜 Scripts

| Script | Description |
|---|---|
| `npm run dev` | Start the dev server with Turbopack |
| `npm run build` | Build for production |
| `npm run start` | Start the production server |
| `npm run lint` | Run ESLint |
| `postinstall` | Generate the Prisma client |

---

## 📁 Project Structure

```
app/
  (admin)/        # Admin pages
  (auth)/         # Sign in / sign up
  (main)/         # Buyer pages (cars, saved cars, test drive)
  waitlist/       # Waitlist page
actions/          # Server actions
components/       # UI components
hooks/            # Custom hooks
lib/              # Prisma, Supabase, helpers, data
prisma/           # Schema and migrations
public/           # Static assets
```

---

## 🖼️ Screenshots

> Add screenshots of the home page, car listing, car details, and admin dashboard here.

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Commit your changes: `git commit -m "Add my feature"`
4. Push to the branch: `git push origin feature/my-feature`
5. Open a pull request

---

## 📄 License

This project is for educational purposes. See the repository for license details.

---

<div align="center">

Made with ❤️ using Next.js

</div>

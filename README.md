# FinTrack - AI-Powered Personal Finance Tracker

FinTrack is a full-stack personal finance application that helps users manage accounts, track income and expenses, set monthly budgets, and understand spending patterns through interactive dashboards. It also supports AI-assisted receipt scanning and automated email insights.

## Features

- Secure authentication and protected routes with Clerk
- Multiple financial accounts with balance tracking
- Create, edit, delete, and categorize transactions
- Monthly budget creation and progress monitoring
- Interactive charts for spending and transaction trends
- AI-assisted receipt scanning with Google Gemini
- Recurring transaction and background workflow support
- Automated email notifications and financial insights
- Rate limiting and request protection with Arcjet
- Responsive interface built with Tailwind CSS

## Technology Stack

- **Frontend:** Next.js 15, React 19, Tailwind CSS, shadcn/ui, Recharts
- **Backend:** Next.js Server Actions and API routes
- **Database:** PostgreSQL hosted on Supabase
- **ORM:** Prisma
- **Authentication:** Clerk
- **AI:** Google Generative AI (Gemini)
- **Background jobs:** Inngest
- **Email:** React Email and Resend
- **Security:** Arcjet and Zod

## Project Structure

```text
actions/        Server actions for accounts, budgets, and transactions
app/            Next.js App Router pages, layouts, and API routes
components/     Reusable application and UI components
data/           Categories and landing-page content
emails/         React Email templates
hooks/          Custom React hooks
lib/            Prisma, Arcjet, Inngest, and utility integrations
prisma/         Database schema and migrations
public/         Images and static assets
```

## Getting Started

### Prerequisites

- Node.js 18.18 or newer
- npm
- A PostgreSQL database
- Clerk, Arcjet, Resend, and Gemini credentials

### 1. Install dependencies

```bash
npm install
```

### 2. Configure environment variables

Copy `.env.example` to `.env.local` and add your own credentials:

```env
NEXT_PUBLIC_CLERK_PUBLISHABLE_KEY=
CLERK_SECRET_KEY=
NEXT_PUBLIC_CLERK_SIGN_IN_URL=/sign-in
NEXT_PUBLIC_CLERK_SIGN_UP_URL=/sign-up
DATABASE_URL=
DIRECT_URL=
ARCJET_KEY=
RESEND_API_KEY=
GEMINI_API_KEY=
```

Never commit `.env.local` or real credentials to GitHub.

### 3. Prepare the database

```bash
npx prisma generate
npx prisma migrate deploy
```

For local development, you may use:

```bash
npx prisma migrate dev
```

### 4. Start the development server

```bash
npm run dev
```

Open `http://localhost:3000` in your browser.

## Available Scripts

```bash
npm run dev      # Start the development server
npm run build    # Create a production build
npm run start    # Start the production server
npm run email    # Preview email templates
```

## Screenshots

Application screenshots are included in `Fintrack_Images.docx`.

## Author

**Ishani Cheke**

## Notes

This repository contains an `.env.example` file with empty placeholders only. You must supply your own service credentials to run every integration locally.

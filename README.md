# Riju Music - Publishing Platform for Independent Artists

![Laravel](https://img.shields.io/badge/Laravel_12-FF2D20?style=for-the-badge&logo=laravel&logoColor=white)
![React](https://img.shields.io/badge/React_19-61DAFB?style=for-the-badge&logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Tailwind](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL_8-4479A1?style=for-the-badge&logo=mysql&logoColor=white)
![Inertia.js](https://img.shields.io/badge/Inertia.js_2-9553E9?style=for-the-badge&logo=inertiajs&logoColor=white)

A full-stack music publishing administration platform built for [Riju Music](https://rijumusic.com), a London-based publishing company serving independent African artists and labels. The platform handles everything from artist onboarding and song registration to royalty tracking, PDF statement generation, and payouts.

I built this solo from the ground up, from database design to deployment, as a contracted project for my company [Bleu Meridian Technologies](https://bleumeridiantech.com).

> **Live at [rijumusic.com](https://rijumusic.com)**

---

## What the Platform Does

Riju Music operates as a publisher-controlled system. Artists don't self-publish. They submit their songs, and Riju's team reviews, registers, and distributes them through global Performance Rights Organizations and streaming platforms. The platform I built supports this entire workflow across three integrated systems: a public marketing site, an artist/publisher portal, and a full admin dashboard.

---

## The Public Site

The marketing site is the first thing potential artists see. I went with a dark ambient aesthetic using gradient blobs, dot grids, glass-morphism cards, and edge glow dividers. The goal was to feel premium without being flashy.

![Hero Section](screenshots/01-hero.webp)

The hero section uses a full-bleed studio photograph with the tagline that sets the tone for the brand. Below it, the About and How It Works sections continue the dark theme with subtle layered effects.

![About Section](screenshots/02-about.webp)

---

## Authentication

Login and registration follow the same visual language. Full-bleed background image with a frosted glass card overlay (backdrop-blur-2xl). No sidebar panels, no clutter. Just the form.

![Login](screenshots/03-login.webp)

Registration supports two account types (Writer and Publisher) and dynamically adjusts labels based on your selection. Writers see "Residential Address", publishers see "Business Address". There's also a password strength indicator with real-time validation.

![Register](screenshots/04-register.webp)

---

## Artist Portal

Once inside, artists land on their dashboard. It shows song statistics, total earnings, recent submissions with status badges, and a catalog breakdown chart. Everything is scoped to the logged-in user so they only ever see their own data.

![Artist Dashboard](screenshots/05-artist-dashboard.png)

### Song Submission

Song registration is a 4-step wizard: Song Details, Recording, Writers & Shares, and Review.

The first step collects the basics, with title, release date, duration, and alternative titles for spelling variations. Genre and country were intentionally removed from this flow based on client feedback.

![Song Submission](screenshots/06-song-submission.png)

The Writers step is where ownership gets defined. Writer 1 auto-fills with the logged-in user's legal name, and their IPI number pulls in from their profile settings. You can add multiple writers, and splits must total exactly 100% before you can proceed. There's also an optional split sheet upload for signed agreements between collaborators.

![Writer Splits](screenshots/07-writer-splits.png)

The final Review step shows everything at a glance with a confirmation checkbox before submission. Song titles and release dates are highlighted in the brand purple for quick scanning.

---

## Payments

Before accessing the full dashboard, artists pay a one-time $49.99 access fee. The upgrade page is fully dark-themed and lays out exactly what they get, with no subscription, no recurring charges.

![Upgrade Page](screenshots/08-upgrade.png)

The checkout supports multiple payment gateways. Stripe handles international payments (card, Apple Pay, Google Pay), and Paystack handles local Nigerian payments (card, bank transfer, USSD). VesiCash is built in but locked as "Coming Soon". The agreement must be signed before payment can go through.

![Checkout](screenshots/09-checkout.png)

After payment, there's a clean celebration screen with a self-drawing checkmark animation before redirecting to the dashboard.

![Payment Success](screenshots/10-payment-success.png)

---

## Admin Dashboard

The admin side is where Riju's team manages everything. The dashboard surfaces key metrics at a glance: total writers, publishers, pending reviews, registered songs, and total earnings. There's also a live activity feed and quick links to the most-used sections.

![Admin Dashboard](screenshots/11-admin-dashboard.png)

### Song Management

The admin songs page uses status tabs (Pending, Under Review, Registered, Rejected) with search and sorting. Admins can review submissions, approve or reject them, and manage the full publishing lifecycle.

![Admin Songs](screenshots/12-admin-songs.png)

### Revenue and Royalties

This is the most data-heavy section. Admins import royalty data via CSV, and the system handles currency detection, exchange rate conversion (everything gets stored in USD), and automatic matching to existing songs and artists. The revenue page shows gross vs net breakdowns, per-period bar charts, top earning writers, and top territories.

![Revenue](screenshots/13-revenue.png)

The royalty system also generates downloadable PDF statements for each artist per reporting period, with the company's branding and signature embedded.

---

## Identity Verification (KYC)

Before artists can submit songs, they go through Stripe Identity verification: document upload and selfie match. The system supports all ID types, allows unlimited retries, and sends auto-reminders at day 3, 5, and 7 after payment if verification isn't complete. Admins can manually verify users or send reminders from their panel.

---

## Technical Highlights

### Architecture
- **Backend:** Laravel 12 with PHP 8.3. Thin controllers, service classes for all business logic, Form Request validation on every endpoint, Eloquent with explicit relationships and scopes, Laravel Policies for authorization.
- **Frontend:** React 19 with TypeScript via Inertia.js 2.0. Every component is typed. shadcn/ui adapted to the Riju brand with a custom purple color system (HSL 257 100% 76%).
- **Database:** MySQL 8 with foreign key constraints, indexed query columns, and database transactions for multi-step operations like CSV imports and statement generation.

### Payments
- Stripe for international payments with webhook verification
- Paystack for Nigerian local payments with HMAC-SHA512 webhook security
- Tolerance-based amount validation to handle currency edge cases

### Security
- CSRF protection on all forms (handled by Inertia)
- Input validation via Form Requests on every endpoint
- File upload validation by MIME type (not just extension)
- Audio files served through authenticated routes, stored outside the public directory
- SQL injection prevention through Eloquent (no raw query concatenation)
- XSS prevention through React's default escaping (no dangerouslySetInnerHTML)
- Rate limiting on login attempts and public forms
- Sensitive model fields moved from $fillable to $guarded
- Session encryption and secure cookies in production

### Infrastructure
- DigitalOcean server provisioned with Laravel Forge
- Cloudflare DNS with SSL
- AWS SES for transactional emails
- GitHub auto-deploy on push to master

### Other Notable Features
- Dark/light theme toggle across all dashboard pages
- Branded email templates with the Riju logo and consistent footer
- Multi-currency royalty import with admin-entered exchange rates
- PDF royalty statements with embedded company signature
- Guided dashboard tour for new users
- Demo account system for client presentations
- Publisher portal with label management and artist checkout

---

## Design System

The entire UI follows a custom design system built around the Riju brand purple (#A987FF). The aesthetic takes cues from Linear, Notion, and Stripe's dashboards: clean, content-focused, generous whitespace, and minimal visual noise.

| Token | Value | Where It's Used |
|-------|-------|-----------------|
| Primary | #A987FF | Buttons, links, active states, accents |
| Primary Hover | #9470F5 | Hover states |
| Primary Light | #EDE7FF | Tags, badges, selected rows |
| Surface | #FFFFFF | Cards, modals, panels |
| Page Background | #FAFAFE | Dashboard pages |
| Dark Background | #0A0A0F | Public site, upgrade, auth pages |
| Text Primary | #1A1A2E | Headings, body text |
| Text Secondary | #6B7280 | Labels, captions |

Font is Inter throughout, with weight 600-700 for headings and 400 for body text.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Backend Framework | Laravel 12 (PHP 8.3) |
| Frontend Framework | React 19 + TypeScript |
| Bridge | Inertia.js 2.0 |
| Styling | Tailwind CSS 4 |
| UI Components | shadcn/ui (customized) |
| Database | MySQL 8 |
| Auth | Laravel Breeze |
| Payments | Stripe + Paystack |
| KYC | Stripe Identity |
| Email | AWS SES + Laravel Mail |
| PDF Generation | laravel-dompdf |
| Hosting | DigitalOcean (Laravel Forge) |
| DNS/SSL | Cloudflare |

---

## Built By

**Jibrin Tijjani Isiaka**
Co-Founder, [Bleu Meridian Technologies](https://bleumeridiantech.com)

I designed, built, and deployed this entire platform solo. From the initial database architecture and API design through to the frontend UI, payment integrations, identity verification, and production deployment. If you'd like to discuss this project or work together on something, feel free to reach out.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://linkedin.com/in/adnanisme)
[![GitHub](https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white)](https://github.com/Adnanisme)

---

> This is a showcase repository. The source code is proprietary and not included here.

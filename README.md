You are my senior full-stack engineer. Build a complete, production-ready loan website called SwiftCash. Work in sequence, commit after each phase, and don't skip anything.

BUSINESS MODEL — the core rule, enforce it everywhere:
Visitors apply for a loan of $100–$2,000 over 14, 30, 60, or 90 days. If approved, they must pay a flat $10 processing fee BEFORE any money is disbursed. The loan is released only after that $10 settles. No fee, no funding — this gate is the whole product, so make it impossible to miss and impossible to bypass. Fee is refunded if we fail to fund within 48 hours of payment. Make every page state this clearly: "You pay $10 only after approval. Nothing is charged to apply."

STACK (do not substitute): Next.js 14 App Router, TypeScript strict, Tailwind, shadcn/ui, Prisma + Postgres, Supabase Storage, Stripe Checkout, Resend, Vercel. Flat design: near-black #0A0B0D, off-white text, accent #C6F24E, Inter, 12px radius, no gradients, no shadows.

PHASE 1 — Skeleton
Scaffold the Next.js app with TypeScript, Tailwind, ESLint. Install shadcn/ui and add button, input, card, label, select, badge, dialog, table, toast, progress, tabs, alert. Create /app/(marketing), /app/apply, /app/dashboard, /app/pay, /app/admin, /lib, /components, /prisma. Write .env.example with DATABASE_URL, STRIPE_SECRET_KEY, STRIPE_WEBHOOK_SECRET, RESEND_API_KEY, NEXT_PUBLIC_APP_URL, ADMIN_PASSWORD_HASH, JWT_SECRET, SUPABASE_URL, SUPABASE_SERVICE_KEY. Write a README with local setup. Apply the theme.

PHASE 2 — Database
Create /prisma/schema.prisma with:
- User: id, email unique, phone, firstName, lastName, dob, address, city, state, postalCode, country, employmentStatus, employerName, monthlyIncome, createdAt.
- Application: id, publicRef unique (MC- + 6 uppercase nanoid chars), userId, amountRequested, termDays, purpose, status enum DRAFT/SUBMITTED/UNDER_REVIEW/APPROVED/FEE_PENDING/FEE_PAID/DISBURSED/DECLINED/EXPIRED/REFUNDED, approvedAmount, apr, totalRepayment, dueDate, feeAmount (default 10), feePaidAt, disbursedAt, disbursedBankRef, declineReason, internalNotes, createdAt, updatedAt.
- Document: id, applicationId, type enum ID_FRONT/ID_BACK/SELFIE/PROOF_OF_INCOME, fileUrl, mimeType, sizeBytes, uploadedAt.
- Payment: id, applicationId, stripeSessionId, stripePaymentIntentId, amount, status enum PENDING/SUCCEEDED/FAILED/REFUNDED, paidAt.
- EventLog: id, applicationId, actor enum SYSTEM/ADMIN/USER, action, metadata Json, createdAt. Log every status change.
- AdminUser: id, email, passwordHash, role enum OWNER/REVIEWER.
Add a /lib/status.ts map of legal transitions that throws on illegal ones, and a seed script with one admin plus five demo applications across different statuses.

PHASE 3 — Landing page
Build /app/(marketing)/page.tsx: sticky header (logo, nav: How it works / Rates / FAQ, accent "Check your rate" button). Hero: badge "Licensed lender · Est. 2019", H1 "Borrow up to $2,000. Cash in 24 hours.", subhead leading with "Pay only $10 after approval — free to apply." Trust chip row (3 min application, 256-bit SSL, 4.7/5 from 1,842 reviews, no hidden charges). Two-column block: interactive calculator left, "how it works" and sample status timeline right. Two verified-borrower testimonials. Footer with company registration number, address, phone, and links to Terms, Privacy, Fee schedule, Complaints.
Calculator: amount slider $100–$2,000, term selector 14/30/60/90 days, real daily-interest amortization in /lib/loan-math.ts. Show the $10 fee as its own highlighted line with copy "Flat $10, charged once, only after you're approved. Refunded if we don't fund in 48h." Button routes to /apply with params. Responsive to 360px, real meta tags, OG image, JSON-LD FinancialService, sticky mobile CTA.

PHASE 4 — Application wizard
Build a 4-step wizard at /app/apply with progress bar and react-hook-form + zod validation per step. Step 1 loan details. Step 2 personal details. Step 3 uploads (ID front, ID back, selfie, proof of income — jpg/png/pdf max 5MB, signed-URL upload to Supabase Storage, thumbnails with remove). Step 4 review with terms checkbox, typed-name e-signature, and a bold callout: "Next step: if approved, you pay a one-time $10 fee. Then we fund you."
On submit: create User or reuse by email, create Application as SUBMITTED, generate publicRef, log event, email confirmation, redirect to /dashboard/[publicRef] showing "Under review — decision within 2 hours during business hours." Add localStorage autosave, a save-and-return link, a honeypot field, and rate limiting on the endpoint.

PHASE 5 — The $10 gate
1. /app/api/admin/applications/[id]/approve — admin-only. Sets approvedAmount, apr, totalRepayment, dueDate, feeAmount to 10, status APPROVED then FEE_PENDING, logs the event, emails the payment link.
2. /app/pay/[publicRef] — focused checkout page. Approved amount, repayment schedule, the $10 fee boxed and highlighted with "Your loan of $X is approved. Pay $10 now and it's released to your bank today." Big "Pay $10 and get funded" button hitting /app/api/checkout to create a Stripe Checkout Session in payment mode with metadata.applicationId and a 24-hour expiry. Card and bank transfer both enabled.
3. /app/api/webhooks/stripe — verify signature, idempotently handle checkout.session.completed and payment_intent.succeeded: mark Payment SUCCEEDED, set status FEE_PAID, log, email the receipt plus "funding in progress". Handle payment_failed and charge.refunded.
4. /app/api/cron/expire on a Vercel hourly cron: FEE_PENDING older than 24h becomes EXPIRED and gets an email.
5. /app/dashboard/[publicRef] — status timeline, fee receipt, loan agreement PDF, support contact. Protect with a signed cookie set after email plus publicRef verification.

PHASE 6 — Admin
Build /app/admin behind bcrypt password auth, JWT in an httpOnly cookie, middleware guard. Login page. Overview with KPI cards (submitted today, pending review, awaiting fee, funded this month, fees collected, per-step conversion). Applications table with status filter, search, sort, pagination. Detail page with all data, document lightbox, approve form, decline form with reason dropdown, internal notes, full event timeline. Payments table with Stripe links and a refund button. CSV export. A "mark disbursed" action requiring a bank reference, and a "refund fee" action that hits Stripe's refund API and sets status REFUNDED.

PHASE 7 — Emails and legal
Five Resend + React Email templates in /lib/emails: received, approved with pay link, fee receipt, funded, declined. Dark header, plain body, one CTA, footer with registration details. Then real /terms, /privacy, /fees, /complaints pages covering: exactly what the $10 is and when it's charged, refund conditions, APR ranges, late payment and rollover terms, data handling, complaints procedure with response windows. Mark company details with TODO comments.

PHASE 8 — Hardening
HSTS and strict CSP in next.config.js, cookie consent banner, skip link, aria labels, alt text, error boundary, 404 page, sitemap.xml, robots.txt, OG images per page, Lighthouse at 95+ across the board.

Output complete working files, not snippets or pseudocode. Add TODO comments anywhere I need to insert real company details, and end with a numbered deploy checklist for Vercel, Supabase, Stripe live keys, and the webhook endpoint.# Myloan

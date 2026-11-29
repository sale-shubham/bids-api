# NobleBid API: online auction platform backend

NobleBid API is the backend of NobleBid, an online auction platform with real-time bidding: a REST API and WebSocket service built with Express 5, TypeScript, Prisma and PostgreSQL, running on AWS Lambda with the Serverless Framework, with Razorpay for payments and checkout.

![TypeScript](https://img.shields.io/badge/TypeScript-typed-3178C6?logo=typescript&logoColor=white)
![Node 24](https://img.shields.io/badge/Node-24-339933?logo=nodedotjs&logoColor=white)
![Express 5](https://img.shields.io/badge/Express-5-000000?logo=express&logoColor=white)
![Prisma](https://img.shields.io/badge/Prisma-7-2D3748?logo=prisma&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-database-4169E1?logo=postgresql&logoColor=white)
![AWS Lambda](https://img.shields.io/badge/AWS-Lambda-FF9900?logo=awslambda&logoColor=white)
![Serverless](https://img.shields.io/badge/Serverless-v4-FD5750?logo=serverless&logoColor=white)

## Live links

| Part | URL | Repository |
|---|---|---|
| Website (marketing and public pages) | https://noblebids.shubsale.in | https://github.com/sale-shubham/bids-website |
| Web app (bidding, selling, admin) | https://bidsapp.shubsale.in | https://github.com/sale-shubham/bids-app |
| REST API (this repo) | https://bidsapi.shubsale.in | https://github.com/sale-shubham/bids-api |

## Features

Members buy and sell with one account (role `MEMBER`). A `SUPER_ADMIN` runs the platform.

### Bidding and auctions
- Auction listings with categories, attribute schemas, browse filters, bulk create and a sold archive.
- Bidding with a minimum increment and anti-sniping extension.
- Scheduled auction closing: starts scheduled auctions, ends due ones, picks the winner and creates the commission.
- Live updates over WebSocket (single-use ticket handshake, guests allowed).
- Second-chance offers when a winner does not pay.

### Payments and checkout
- Razorpay Orders API for seller commission payments, with an HMAC-verified, idempotent webhook.
- In-app winner checkout with held funds, release and refunds through Razorpay Route.
- Seller payout accounts (Razorpay linked accounts).
- Refundable bid deposits.
- GST invoices as PDFs.
- Paid featured listings and referral credits.

### Trust and safety
- Strikes and suspension for unpaid sales.
- Shill-bid signals with a daily scan and admin review.
- Reports and a moderation queue.
- Seller reviews and ratings.
- Rate limiting, Helmet, Joi validation and HTML sanitizing.

### Engagement
- Watchlist and ending-soon alerts.
- Saved-search alerts.
- Follow a seller, lot Q&A, leaderboard and seller pages.
- Notifications by email (SES), in-app inbox and Web Push, with per-type preferences.
- Seller analytics.

### Admin
- Admin API for members, auctions, categories, reports, risk review, settings, legal pages and retention purge.

## Tech stack

| Area | Technology |
|---|---|
| Language and runtime | TypeScript, Node 24 |
| Web framework | Express 5 with `@codegenie/serverless-express` |
| Database | PostgreSQL through Prisma 7 (`@prisma/adapter-pg`) |
| Compute and deploy | AWS Lambda, API Gateway (HTTP and WebSocket), EventBridge, Serverless Framework v4, region `ap-south-1` |
| Messaging and storage | SQS (notify queue and DLQ), S3 with optional CloudFront, SES |
| Payments | Razorpay (Orders API and Route) |
| Validation and security | Joi, Helmet, `express-rate-limit`, `sanitize-html`, JWT in httpOnly cookies |
| Other | `ws`, `web-push`, `pdfkit`, EJS email templates, pino |
| Tests | Vitest, Supertest |

## Architecture

One Express app serves HTTP requests through the `api` Lambda, which also handles API Gateway WebSocket events. Scheduled Lambdas (EventBridge) close auctions, send ending-soon alerts, run sales maintenance and the risk scan, and purge old data. Notifications go through an SQS queue to a worker Lambda that sends email, push and WebSocket messages. Money is stored as integer paise. Details: [readme/ARCHITECTURE.md](readme/ARCHITECTURE.md).

## Getting started

Requirements: Node 24 (see `.nvmrc`), npm and a PostgreSQL database.

```bash
npm install
# create a .env file; variable names are listed in .env.production.example
npm run prisma:generate
npm run prisma:migrate:dev
npm run prisma:seed
npm run dev
```

`npm run dev` starts a local Express server with a local WebSocket server at `/ws` and timers in place of EventBridge. Stub drivers for email and payments let you run without SES or Razorpay. Never commit `.env` or secrets.

## Scripts

| Script | What it does |
|---|---|
| `npm run dev` | Local server with reload (`tsx watch index.js`) |
| `npm start` | Local server without reload |
| `npm run typecheck` | `tsc --noEmit` |
| `npm test` | Vitest run |
| `npm run test:coverage` | Vitest with coverage |
| `npm run check` | Typecheck and tests |
| `npm run prisma:generate` | Generate the Prisma client |
| `npm run prisma:migrate:dev` | Create and apply a migration in development |
| `npm run prisma:migrate:deploy` | Apply existing migrations |
| `npm run prisma:migrate:reset` | Reset the database (destructive) |
| `npm run prisma:seed` | Seed Super Admin, default settings, categories and legal pages |
| `npm run seed:demo` | Add demo data |
| `npm run seed:demo:clean` | Remove demo data |
| `npm run prisma:studio` | Open Prisma Studio |
| `npm run job:close` | Run one auction close pass by hand |
| `npm run job:sales` | Run one sales maintenance pass |
| `npm run job:risk` | Run one shill-bid risk scan |
| `npm run env:sync` | Sync env values with GitHub (`scripts/github-env-sync.mjs`) |

Production builds (`build:lambda`) are not run locally; they run in CI.

## Testing

```bash
npm run check
```

This runs the TypeScript typecheck and the Vitest suite. Pull requests run the same check in CI. Conventions: [readme/methods/testing.md](readme/methods/testing.md).

## Deployment

Builds and deploys run in CI only, with the Serverless Framework v4 on AWS (`ap-south-1`). Pushes to `dev` and `main` select the `dev` and `prod` stages. Do not build or deploy from a local machine. Guide: [readme/flows/deployment.md](readme/flows/deployment.md). Go-live checklist: [docs/GO-LIVE.md](docs/GO-LIVE.md).

## Documentation

Start with [readme/ARCHITECTURE.md](readme/ARCHITECTURE.md) and [PROJECT_STRUCTURE.md](PROJECT_STRUCTURE.md).

### Flows

| Doc | Topic |
|---|---|
| [auth](readme/flows/auth.md) | Email and password auth, members, uploads |
| [auctions](readme/flows/auctions.md) | Listings, browse filters, bulk create, sold archive |
| [categories](readme/flows/categories.md) | Category tree, attribute schemas |
| [bidding](readme/flows/bidding.md) | Bids, closing, anti-sniping |
| [websocket](readme/flows/websocket.md) | Live updates |
| [notifications](readme/flows/notifications.md) | Notify pipeline, in-app inbox |
| [notification-preferences](readme/flows/notification-preferences.md) | Per-type email and push preferences |
| [payments](readme/flows/payments.md) | Seller commissions via Razorpay |
| [checkout](readme/flows/checkout.md) | Winner checkout, held funds, refunds |
| [payouts](readme/flows/payouts.md) | Seller payout accounts |
| [deposits](readme/flows/deposits.md) | Bid deposits |
| [strikes](readme/flows/strikes.md) | Strikes and second-chance offers |
| [risk](readme/flows/risk.md) | Shill-bid detection |
| [reports](readme/flows/reports.md) | Reports and moderation |
| [reviews](readme/flows/reviews.md) | Seller ratings |
| [questions](readme/flows/questions.md) | Lot Q&A |
| [watchlist](readme/flows/watchlist.md) | Watchlist |
| [saved-searches](readme/flows/saved-searches.md) | Saved-search alerts |
| [follows](readme/flows/follows.md) | Follow a seller |
| [analytics](readme/flows/analytics.md) | Seller analytics |
| [leaderboard](readme/flows/leaderboard.md) | Leaderboard and seller pages |
| [featured](readme/flows/featured.md) | Paid featured listings |
| [referrals](readme/flows/referrals.md) | Referral credits |
| [invoices](readme/flows/invoices.md) | GST invoices |
| [legal-pages](readme/flows/legal-pages.md) | Legal pages, public settings, contact |
| [admin](readme/flows/admin.md) | Admin API |
| [deployment](readme/flows/deployment.md) | AWS, CI, env vars, domains |

### Methods

| Doc | Topic |
|---|---|
| [validation](readme/methods/validation.md) | Joi validation |
| [prisma](readme/methods/prisma.md) | Prisma conventions |
| [security](readme/methods/security.md) | Env and rate limits |
| [http](readme/methods/http.md) | HTTP utilities |
| [testing](readme/methods/testing.md) | Testing |
| [pdf](readme/methods/pdf.md) | PDF branding |

### Project docs

- [docs/DECISIONS.md](docs/DECISIONS.md): product decisions and known limits
- [docs/DOC_SYNC.md](docs/DOC_SYNC.md): which docs to update for which change
- [docs/GO-LIVE.md](docs/GO-LIVE.md): go-live checklist
- [AGENTS.md](AGENTS.md): agent and deployment notes

## Related repositories

- [bids-app](https://github.com/sale-shubham/bids-app): the NobleBid web app
- [bids-website](https://github.com/sale-shubham/bids-website): the NobleBid website

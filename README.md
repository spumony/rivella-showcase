# Rivella

AI assistant for service businesses, built as a multi-tenant SaaS. A client wrote to the business's Telegram bot, and an assistant on the Claude API answered questions and booked the visit. It ran in production at several businesses, including a sim-racing club, in 2026.

<p align="center">
  <img src="docs/chat-demo.gif" width="360" alt="Telegram chat: the assistant quotes a price, collects the client's name and phone, and sends a booking request">
</p>

Screenshots show a demo business with sample data.

## What the assistant did

- Answered clients in Telegram from the business's knowledge base, using PostgreSQL full-text search.
- Qualified leads and booked appointments through the YClients API.
- Handed the conversation over to a human manager.

## Admin panel

Conversations with clients and their booking status:

![Conversations](docs/conversations.png)

Conversion, bookings per day and room utilization:

![Analytics](docs/analytics.png)

The knowledge base the assistant answers from:

![Knowledge base](docs/knowledge.png)

## How it was built

- Tool calling over 15 tools in a bounded loop. A validator checked every reply before it was sent.
- Five scheduled automations: reminders, post-visit follow-up, no-show detection, abandoned-booking recovery and a daily digest.
- Multi-tenant NestJS API with tenant-scoped data, and a Next.js admin.

## Stack

| Layer | Tech |
|---|---|
| API | NestJS, Prisma, PostgreSQL, grammY, Claude API |
| Admin | Next.js, Tailwind CSS, Radix UI |
| Repo | pnpm workspaces |
| Delivery | Docker, GitHub Actions, VPS |

## Testing and delivery

- 138 API tests in Jest and an OpenAPI spec.
- GitHub Actions ran the tests, built Docker images and deployed them to a VPS.

I built and ran it solo.

The source is private. I'm happy to walk through the code on a call: chumak.aleksandr96@gmail.com

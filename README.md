# fe-Mail

An email client interface exploring a calmer, more intentional inbox experience. Built with Next.js, React and Tailwind CSS.

## Implementation

- NextAuth Google OAuth integration
- Email, attachment and send API routes
- React interface and Radix UI primitives
- Nodemailer for email handling

## Local development

Requires a Node.js version supported by Next.js 16 (20.9 or later), npm and a Google OAuth client.

```bash
npm ci
cp .env.example .env.local
npm run dev
```

Open http://localhost:3000. Configure the Google OAuth callback URL for your local application and set a strong, unique NextAuth secret. Do not commit real credentials.

```bash
npm run lint
npm run build
```

## Project status

This repository contains an email-client implementation, not an audited production email service. OAuth flows, scopes, handling of untrusted email content, attachment limits and actual delivery should be tested with a dedicated test account before deployment. Never test with private mail or distribute real credentials.

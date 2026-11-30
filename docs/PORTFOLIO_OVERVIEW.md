# Aurona Academy — Portfolio Overview

> A responsive education-services website with a custom server-side enquiry workflow.

**Repository:** https://github.com/Adelegan-JD/auronaacademy  
**Live website:** https://auronaacademy-nine.vercel.app

## Product overview

Aurona Academy's website presents its education services and provides a public enquiry path. The repository implements a custom enquiry API rather than relying solely on a third-party form embed.

## Technical implementation

- Next.js App Router, React and TypeScript.
- Tailwind CSS 4 and project CSS design system.
- Zod request validation.
- Supabase PostgreSQL through a server-side REST API.
- Resend REST API for email notifications.

## Enquiry workflow

The public form submits to `/api/enquiries`. The server validates the request, applies a database-backed limit of five submissions per hashed network identifier per hour, stores the enquiry, and then attempts email notification. The README documents that a failed or unconfigured email notification does not discard the stored enquiry.

## Security and operational notes

The documented design keeps the Supabase service-role key, Resend API key and rate-limit salt server-side. The database migration enables row-level security and removes public/anonymous access. Production launch requires environment configuration, applying the migration, verifying the sender identity, reviewing privacy and retention details, and testing enquiries.

## Project status

The repository documents the implementation and deployment process. Confirm the current production environment and integrations before treating all launch gates as complete.

## Repository scope

This is supplementary portfolio documentation. It does not replace the existing README or modify application code.

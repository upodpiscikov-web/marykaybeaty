# Andrei Bondarenco

**Full-Stack Developer · React Native / Supabase · Web App Security**
Chișinău, Moldova · [email] · [phone] · [linkedin.com/in/your-handle] · [github.com/upodpiscikov-web](https://github.com/upodpiscikov-web)

---

## Summary

Full-stack developer and Computer Networks student at CEITI. I build and ship complete products on my own, from database schema and row-level security to the mobile UI and the deploy pipeline. My main stack is TypeScript, React Native (Expo) and Supabase/Postgres. I also run **Harden & Ship**, a freelance service that audits and fixes security and production-readiness problems in apps built with AI tools (Lovable, Bolt, v0, Replit, Cursor). I speak Romanian, English and Russian, and I'm available for remote work on EU and US-morning hours (UTC+2/+3).

---

## Projects & Experience

### Founder & Engineer: Harden & Ship
*Freelance production-hardening service for AI-built web apps · Sep 2026 – Present · Remote*

- Built and launched the service website from scratch in HTML/CSS/JS, following a Figma design direction. It has self-hosted fonts, light and dark themes, accessible contrast and focus states, scroll animations, and privacy, terms, refund and cookie pages.
- Wrote an open-source **production-readiness audit checklist** that covers auth and sessions, Supabase RLS, secrets handling, rate limiting, indexing, N+1 queries and deploy safety. Each item has a fast test, a severity level and the standard fix.
- Published a **reproducible security case study**. I built a typical AI-generated waitlist app, showed that disabled RLS let anyone read every signup's email with only the public anon key, fixed it with scoped insert-only policies and revoked grants, and checked the fix with `curl` and the Supabase security advisor.
- Designed three fixed-price offers (a $500 audit, a $2,500 hardening sprint and an $800/month care plan), set up Cal.com booking, and wrote a prospecting playbook and pipeline tracker for finding clients.

### Creator: DimeSkill (Basketball & Gym Training Apps)
*Cross-platform mobile + web app · 2026 · [github.com/upodpiscikov-web/DimeSkill](https://github.com/upodpiscikov-web/DimeSkill)*

- Built two training apps (basketball and gym) in a **Turborepo + pnpm monorepo** with **Expo / React Native, TypeScript and Expo Router**. The apps share internal packages for UI components and theme, Supabase client, typed database models, plan templates, achievements, nutrition and legal content.
- Built these features: authentication with email confirmation, training plans, drill and session logging with full CRUD, session history, an achievements engine, nutrition and calorie tracking, a reaction-time trainer and profile editing.
- Shipped to more than one platform: an **Android APK via EAS Build** and a **web export deployed on Vercel**. Along the way I fixed a CI package-manager bootstrap failure and Android safe-area layout issues.
- Took care of product-quality details: legal and consent screens, accessibility fixes, a full visual redesign with a custom design language, and a fix for a bug where achievements from one sport showed up in the other.

### Creator: Hoop & Lift Tracker
*Web app · Jun 2026 · [github.com/upodpiscikov-web/hoop-lift-tracker](https://github.com/upodpiscikov-web/hoop-lift-tracker)*

- Built a responsive training tracker in **vanilla JavaScript, HTML and CSS** with a **Supabase** backend. It has email/password login, a calendar of training days, shooting-percentage tracking by shot type and court spot, and a lifting log with estimated one-rep max.
- Designed the Postgres schema with **Row Level Security** so each user can only read and write their own data. Drew the progress charts myself without a charting library.
- Wrote step-by-step setup documentation so non-developers can deploy their own copy.

---

## Technical Skills

| Area | Tools |
|---|---|
| **Languages** | TypeScript, JavaScript, SQL, HTML5, CSS3 |
| **Frontend & Mobile** | React, React Native, Expo & Expo Router, responsive and accessible UI, design systems/theming |
| **Backend & Data** | Supabase (Auth, Postgres, REST), PostgreSQL, Row Level Security policies, schema design |
| **Security** | Web app security auditing, RLS/access control, secrets management, session and auth hardening, rate limiting |
| **DevOps & Tooling** | Git & GitHub, Turborepo, pnpm, EAS Build, Vercel, Netlify, CI/CD basics |
| **Networking** | Computer networks fundamentals (field of study) |
| **Design** | Figma, UI/UX, visual design, motion |
| **Also** | AI-assisted development (Claude Code, Cursor), technical writing, Microsoft Office |

## Education

**CEITI: Centre of Excellence in Informatics and Information Technologies**, Chișinău
*Computer Networks (Rețele de calculatoare)* · 2023 – [expected graduation year]

**“Mihai Eminescu” Theoretical Lyceum**, Dubăsari · Graduated 2023

## Languages

Romanian: fluent · English: fluent · Russian: fluent

## Interests

Basketball and strength training (they inspired DimeSkill and Hoop & Lift), security research, building in public.

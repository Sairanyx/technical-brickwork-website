<div align="center">

<a href="https://technicalbrickwork.co.uk"><img src=".github/assets/banner.jpg" alt="Technical Brickwork: Built to Last. Brick by Brick." width="100%"></a>

<br><br>

[![Website status](https://img.shields.io/website?url=https%3A%2F%2Ftechnicalbrickwork.co.uk&style=flat-square&label=website&labelColor=1a1a1a&up_message=live&up_color=c8a96e&down_message=offline&down_color=686868)](https://technicalbrickwork.co.uk)
[![Last commit](https://img.shields.io/github/last-commit/Sairanyx/technical-brickwork-website?style=flat-square&labelColor=1a1a1a&color=c8a96e)](https://github.com/Sairanyx/technical-brickwork-website/commits/main)
[![Google: ranked first](https://img.shields.io/badge/Google-ranked_%231-c8a96e?style=flat-square&labelColor=1a1a1a&logo=google&logoColor=c8a96e)](#seo)
![Built for Technical Brickwork](https://img.shields.io/badge/built_for-Technical_Brickwork-c8a96e?style=flat-square&labelColor=1a1a1a)

![Vite](https://img.shields.io/badge/Vite-1a1a1a?style=flat-square&logo=vite&logoColor=c8a96e)
![JavaScript](https://img.shields.io/badge/Vanilla_JS-1a1a1a?style=flat-square&logo=javascript&logoColor=c8a96e)
![CSS](https://img.shields.io/badge/CSS-1a1a1a?style=flat-square&logo=css&logoColor=c8a96e)
![Netlify](https://img.shields.io/badge/Netlify-1a1a1a?style=flat-square&logo=netlify&logoColor=c8a96e)
![Supabase](https://img.shields.io/badge/Supabase-1a1a1a?style=flat-square&logo=supabase&logoColor=c8a96e)

**Website for Technical Brickwork Ltd, a family-run bricklaying and masonry company in Harrow, London.**

[Visit the site](https://technicalbrickwork.co.uk) · [Get a quote](https://technicalbrickwork.co.uk/quote) · [Run it locally](#running-locally) · [Security](#security)

</div>

## Overview

A rebuild of an older WordPress site as a static, fast, dependency-light
production site, with a lead capture form and a private admin dashboard.

- **Homepage:** services, project gallery, team and contact details
- **Quote form:** two steps, with spam protection and rate limiting
- **Admin dashboard:** private area for managing enquiries
- **Found on Google:** ranked first, with SEO built in from the start
- **No framework:** Vite is the only npm dependency, and only at build time

## How it works

```mermaid
%%{init: {"theme": "base", "themeVariables": {"primaryColor": "#2a2a2a", "primaryTextColor": "#f2f2f2", "primaryBorderColor": "#c8a96e", "lineColor": "#c8a96e", "edgeLabelBackground": "#1a1a1a", "tertiaryTextColor": "#f2f2f2"}}}%%
flowchart LR
    V([Visitor]) --> Q[Quote form]
    Q --> S[submit-quote function]
    S --> D[(Supabase)]
    A([Admin]) --> I[Netlify Identity login]
    I --> L[leads function]
    L <--> D
```

Enquiries are handled server side, so the browser never talks to the database.

## Stack

| Part | Used for |
| --- | --- |
| Vite, vanilla JS, CSS custom properties | Static front end |
| Netlify | Hosting, functions, forms and admin login |
| Supabase (PostgreSQL) | Lead storage |
| Zoho | Email |

### Colours

Design tokens are defined at the top of `src/style.css`.

| | Token | Value |
| :---: | --- | --- |
| ![](https://img.shields.io/badge/-%20-c8a96e?style=flat-square) | `--accent` | `#c8a96e` |
| ![](https://img.shields.io/badge/-%20-1a1a1a?style=flat-square) | `--bg-base` | `#1a1a1a` |
| ![](https://img.shields.io/badge/-%20-2a2a2a?style=flat-square) | `--bg-surface` | `#2a2a2a` |
| ![](https://img.shields.io/badge/-%20-b0b0b0?style=flat-square) | `--text-secondary` | `#b0b0b0` |
| ![](https://img.shields.io/badge/-%20-f2f2f2?style=flat-square) | `--text-primary` | `#f2f2f2` |

## Running locally

```bash
npm install
npx netlify dev
```

Use `netlify dev` rather than `npm run dev`, so the functions run too.

Copy `.env.example` to `.env` and fill in your own values.

## SEO

**Ranked #1 on Google.** The groundwork behind it:

- **Structured data:** `LocalBusiness` schema with location, opening hours and
  service area
- **Local targeting:** titles and descriptions written for bricklaying in Harrow
  and London
- **Search Console:** verified with Google, with a sitemap and `robots.txt`
- **Clean URLs:** readable page addresses and a canonical link on the homepage
- **Social previews:** Open Graph and Twitter cards for shared links

## Security

- **No database credentials in the browser.** All Supabase access goes through
  the Netlify Functions.
- **Row Level Security** blocks public access to customer enquiries at the
  database level.
- **Verified admin access.** Sessions are checked inside the function, not only
  in the UI, with an email allowlist on top of the login.
- **Protected public form** with a honeypot field, server-side validation,
  request size limits and rate limiting.
- **Escaped output.** Enquiry data is escaped before it is rendered in the
  dashboard.
- **Hardened responses.** Security headers are set site-wide, and the dashboard
  is never cached or indexed.

To report a security concern, email
[info@technicalbrickwork.co.uk](mailto:info@technicalbrickwork.co.uk).

<details>
<summary><b>Project structure</b></summary>

```
public/images/        Site images
src/
  main.js             Homepage entry
  quote.js            Quote form
  admin.js            Admin dashboard
  legal.js            Legal pages entry
  style.css           Homepage styles and design tokens
  legal.css           Legal page styles
  components/         Nav, animations, footer, page transitions
netlify/functions/
  submit-quote.js     Accepts form submissions
  leads.js            Reads and updates leads
index.html            Homepage
quote.html            Quote form
admin.html            Admin dashboard
privacy.html          Privacy policy
cookies.html          Cookie policy
terms.html            Website terms
```

</details>

<details>
<summary><b>Database</b></summary>

PostgreSQL table `quotes`: `id`, `created_at`, `name`, `phone`, `email`,
`postcode`, `contact_method`, `service`, `message`, `status`.

</details>

## Deployment

Netlify deploys continuously from GitHub. Every push to `main` rebuilds and
publishes the site.

## Built by

**Eduard Rednic** ([github.com/Sairanyx](https://github.com/Sairanyx))

B.Eng. ICT student (Data Engineering and AI), Turku University of Applied
Sciences. R&D Student Assistant, AIS Lab.

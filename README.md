# Obrii Studio

Website for **Obrii Studio**, a digital content agency (video production, social media content and account management). The site's job is lead generation: show the studio's work and turn visitors into project requests.

## Features

- **Landing:** hero, services, selected projects, how we work, pricing, call to action.
- **Portfolio:** grid of all projects with filtering by content type; video embeds from Vimeo and YouTube.
- **Contact form:** project type, budget range, timeline and details (UI done; email delivery is the next feature).
- **Content in a headless CMS:** every landing section, project, service, price and SEO field is edited in Sanity Studio, not in code.
- **EN / FR** with `next-intl`, including localized CMS content.

## Stack

| Area | Tools |
| --- | --- |
| Framework | Next.js 16 (App Router), React 19, TypeScript |
| CMS | Sanity (schemas, Studio, image pipeline), next-sanity |
| UI | Tailwind CSS 4, Radix UI, class-variance-authority |
| i18n | next-intl |

## How it's built

- Sanity schemas for services, pricing, process, projects, settings and SEO; a seed script moved the original JSON copy into the cloud dataset.
- Landing sections read their content from Sanity and stay statically rendered.
- Work is planned feature by feature in [`context/features/`](./context/features), each merged from its own branch.

## Running locally

```bash
npm install
# .env.local: NEXT_PUBLIC_SANITY_PROJECT_ID, NEXT_PUBLIC_SANITY_DATASET, SANITY_API_READ_TOKEN
npm run dev            # http://localhost:3000
npm run seed:sanity    # fill a Sanity dataset with the starter content
```

---

Built by [Dmytro Bondar](https://github.com/DagassaCoop) · Frontend / Fullstack Developer · Toronto

---
name: codershub-seo
description: >
  Sub-skill for SEO strategy and implementation at CodersHub. Use when
  optimizing pages, writing meta tags, creating blog content for search,
  building backlinks, or tracking search performance. Trigger on: "SEO",
  "search ranking", "meta tags", "keywords", "blog post", "organic traffic",
  "Google Search Console", "sitemap", "backlinks", "content SEO".
---
# SEO Sub-Skill
## Target Keywords (Priority)
| Keyword | Language | Target Page |
|---|---|---|
| bootcamp développeur Cameroun | FR | /fr/devcore |
| coding bootcamp Cameroon | EN | /en/devcore |
| formation tech Afrique | FR | /fr/ (homepage) |
| startup incubation Yaoundé | EN | /en/labs |
| tech community Cameroon | EN | /en/hubconnect |
| design agency Douala | EN | /en/designhub |

## On-Page SEO Checklist (every page)
- [ ] Title tag: 50–60 chars, includes primary keyword
- [ ] Meta description: 150–160 chars, includes CTA
- [ ] H1: one per page, matches search intent
- [ ] Alt text on all images (EN + FR)
- [ ] Canonical URL set
- [ ] Schema markup (Course schema for DevCore, Organization for homepage)
- [ ] Open Graph tags for social sharing

## Blog Content Strategy
- 2 posts/month minimum per arm
- Format: problem → solution → CodersHub angle
- Length: 800–1500 words
- Always include: EN version + FR version
- Internal linking: link to relevant arm pages

## Technical SEO
- Sitemap: auto-generated at `/sitemap.xml` (Next.js)
- Robots.txt: allow all, block `/admin/*` and `/api/*`
- Core Web Vitals target: LCP <2.5s, CLS <0.1, FID <100ms

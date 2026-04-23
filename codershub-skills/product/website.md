---
name: codershub-website
description: >
  Sub-skill for the main CodersHub marketing website. Use when building or
  updating landing pages, the homepage, blog, SEO pages, arm overview pages,
  or the public-facing parts of the platform. Trigger on: "website", "landing
  page", "homepage", "blog", "marketing site", "public page", "web page",
  "codershublabs.com", "web app", "web design".
---
# Main Website Sub-Skill (apps/web)
## Page Structure
```
/ (homepage)
/about
/about/our-story
/ecosystem
/devcore (bootcamp landing)
/labs (incubation landing)
/hubconnect (community landing)
/designhub (design services)
/techspire (research)
/blog
/blog/[slug]
/careers
/contact
/[locale]/* (all above in /fr/ and /en/)
```
## Homepage Sections (in order)
1. Hero: tagline + CTA (enroll / join community)
2. Stats bar: students trained, startups incubated, community members, cities
3. Ecosystem overview: 6 arm cards
4. Featured testimonials (3 rotating)
5. Upcoming events (from HubConnect)
6. Latest blog posts (3)
7. Partners/sponsors logos
8. Footer: links, social, language switcher

## Performance Requirements
- LCP < 2s on 3G (Africa mobile constraint)
- No render-blocking scripts
- Hero image: WebP, max 100KB
- Above-fold content: zero layout shift (CLS < 0.05)

## CTA Hierarchy
1. Primary: "Join the next cohort" (DevCore enrollment)
2. Secondary: "Join the community" (HubConnect/free)
3. Tertiary: "Learn more" (arm pages)

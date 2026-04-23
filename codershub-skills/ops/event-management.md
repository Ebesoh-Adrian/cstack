---
name: codershub-events
description: >
  Sub-skill for event management at CodersHub — planning tech talks, hackathons,
  networking mixers, workshops, Demo Days, and the annual TechSpire Summit.
  Trigger on: "event", "organize event", "hackathon", "tech talk", "workshop",
  "Demo Day", "networking event", "event planning", "RSVP", "event promotion",
  "live stream", "event logistics".
---
# Event Management Sub-Skill

## Event Types & Owners
| Type | Owner | Frequency | Capacity |
|---|---|---|---|
| Tech Talk | Any arm lead | Monthly | 50–200 |
| Workshop | DevCore lead | Per cohort | 20–50 |
| Hackathon | HubConnect lead | Quarterly | 30–100 teams |
| Networking Mixer | HubConnect lead | Bi-monthly | 50–150 |
| Demo Day | Labs lead | Every 6 months | 100–300 |
| TechSpire Summit | TechSpire lead | Annual | 200–500 |
| Community AMA | CMO / Arm lead | Monthly | Unlimited (virtual) |

## Event Planning Timeline
```
T-6 weeks:  Set date, book venue (if in-person), confirm speakers/agenda
T-4 weeks:  Create HubConnect event page + RSVP form live
            Begin WhatsApp + social media promotion
T-3 weeks:  Email to community + leads in CRM
T-2 weeks:  Confirm A/V, catering (if applicable), volunteers
T-1 week:   Final WhatsApp blast, reminder to RSVPs
T-2 days:   Confirm headcount with venue
T-1 day:    Speaker briefing, volunteer briefing, tech check for livestream
Event day:  Setup 2h early, photographer/recorder assigned
T+1 day:    Thank-you message to attendees, share recording link
T+1 week:   Post recap (photos + highlights) on all channels
```

## HubConnect Event Object
```typescript
{
  title: string (EN + FR),
  type: 'tech_talk' | 'hackathon' | 'mixer' | 'workshop' | 'demo_day' | 'summit',
  arm: string,
  date: DateTime,
  end_date: DateTime,
  location: string,           // "Yaoundé, CM" | "Virtual" | "Hybrid"
  stream_url?: string,        // YouTube/Zoom link for virtual
  rsvp_limit?: number,
  is_free: boolean,
  price_xaf?: number,
  agenda: { time: string, title: string, speaker?: string }[]
}
```

## Livestream Setup
- Platform: YouTube Live (primary) + Discord stage (secondary)
- Equipment checklist: laptop, external mic, ring light, stable internet (use hotspot backup)
- Backup: pre-record key segments in case of connectivity issues
- Recording: always record, upload to YouTube within 48h, share link on HubConnect

## Sponsorship Tiers (per event)
| Tier | XAF | Benefits |
|---|---|---|
| Bronze | 50,000 | Logo on event page + verbal mention |
| Silver | 150,000 | Logo + banner at venue + social post |
| Gold | 300,000 | Logo + banner + 5-min speaking slot + email feature |
| Title Sponsor | 500,000+ | Named event ("X presents CodersHub Demo Day") + all above |

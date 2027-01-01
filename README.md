# Free printable nonograms by GrandGrid Studio

Giant and hard picture logic puzzles (nonograms, griddlers, hanjie) for adults. Every free puzzle below has exactly one solution and needs no guessing. Solve it in your browser or print it.

- [All free nonograms](https://yanivtager.github.io/Nonogramproject2026/)
- [Giant printable nonogram (free 25x25 sample, 200x200 puzzles)](https://yanivtager.github.io/Nonogramproject2026/giant-nonogram/)
- [Free printable 100x100 nonogram: Mountain Lake](https://yanivtager.github.io/Nonogramproject2026/printable-100x100-nonogram/)
- [Hard nonograms for adults: The Lighthouse, 30x30](https://yanivtager.github.io/Nonogramproject2026/hard-nonograms-for-adults/)
- [National Puzzle Day (January 29) free hard nonogram: The Gift Box, 30x30](https://yanivtager.github.io/Nonogramproject2026/national-puzzle-day/)

Want a bigger project? Printable PDF downloads on Etsy:

- [45 Mega Nonogram Puzzles bundle](https://www.etsy.com/listing/4454210115/the-ultimate-masterpiece-bundle-45-mega?utm_source=github&utm_medium=readme&utm_campaign=github-readme)
- [The giant 200x200 Colossus nonogram](https://www.etsy.com/listing/4454075252/expert-mega-nonogram-the-colossus-series?utm_source=github&utm_medium=readme&utm_campaign=github-readme)

---

# GrandGridStudio — Automated Marketing Operations

AI-powered marketing and customer service system for the GrandGridStudio Etsy nonogram puzzle shop.

## Architecture

- **Claude Code + Computer Use**: Orchestration engine running on a cloud VM
- **Supabase**: Database for puzzle catalog, marketing posts, message handling, escalation queue
- **Resend**: Email notifications for escalations and daily summaries
- **Lovable App**: Nonogram puzzle generation and teaser image export

## Project Structure

```
├── supabase/
│   ├── migrations/
│   │   ├── 001_initial_schema.sql    # Database tables
│   │   └── 002_seed_faq.sql          # FAQ knowledge base (20 entries)
│   └── functions/
│       └── send-escalation-email/    # Edge Function for escalation notifications
├── prompts/
│   ├── system-context.md             # Brand identity, rules, tone
│   ├── morning-sweep.md              # 08:00 — message check + respond
│   ├── content-run.md                # 12:00 — generate + post content
│   ├── afternoon-sweep.md            # 18:00 — message check + reminders
│   └── night-summary.md              # 22:00 — daily summary email
├── config/
│   ├── crontab.txt                   # Cron schedule (4 runs/day)
│   └── .env.example                  # Environment variables template
└── scripts/
    └── setup-vm.sh                   # Cloud VM setup script
```

## Setup

1. Provision a cloud VM (Hetzner, DigitalOcean, or Oracle Cloud free tier)
2. Run `scripts/setup-vm.sh`
3. Create Supabase project and run migrations in SQL Editor
4. Deploy Edge Function: `supabase functions deploy send-escalation-email`
5. Configure `.env` with your keys
6. Set up browser profiles with platform logins
7. Cron handles the rest — check your email for escalations and daily reports

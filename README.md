# Lenny's Greatest Hits

**102 AI-generated songs from Lenny Rachitsky's podcast and newsletter archive.**

Live site: [lennys-greatest-hits.vercel.app](https://lennys-greatest-hits.vercel.app)

Built for Lenny Rachitsky's "build something cool with my data" contest — and won.

---

## What Is This

Lenny has 638 pieces of content (349 newsletters, 289 podcasts) packed with hard-won wisdom from the best operators in tech. Most people have read maybe 10–20 of them.

Songs stick in your head. If you can hum the lesson, you remember it.

The goal: take Lenny's best ideas and turn them into genuinely catchy songs — tech culture anthems — that you'd actually add to a playlist. Think Hamilton, not Schoolhouse Rock. Catchy first, educational second.

102 songs. 11 albums. Real stories about real people: Brian Chesky, Nikita Bier, Andy Johns, and more.

---

## The Stack

| Layer | Tool |
|---|---|
| Web app | Next.js + Tailwind + shadcn/ui + TypeScript |
| Deployment | Vercel |
| Song generation | Suno v5 |
| AI coding | Claude Code (Sonnet 4.6) |
| Content research | Lenny MCP (custom MCP server for Lenny's archive) |
| Package manager | pnpm |
| Animations | framer-motion |
| Audio visualization | wavesurfer.js |
| Analytics | PostHog |

---

## How the Songs Were Made

Every song went through a two-phase pipeline:

**Phase 1 — Research**
Claude Code read Lenny's source material via MCP, extracted the story, key quotes, and emotional core of each episode or newsletter.

**Phase 2 — Songwriting**
Claude wrote full lyrics following strict quality rules: show don't tell, concrete imagery over abstract frameworks, evolving choruses, one killer line per song. Then it self-critiqued and rewrote before generating a Suno-ready style prompt.

**Generation**
Suno v5 generated 3 versions per song. The best version was picked, uploaded, and added to the app.

Songs ran in batches of 10–15. Each batch included explicit feedback that carried forward to the next.

---

## Quality Bar

- **Universal Music quality** — would you send this Spotify link to a friend?
- **No AI slop** — tasteful, minimal, human-feeling
- **Specificity wins** — real names, real numbers, real moments
- **Genre matches content energy** — acoustic indie, neo-soul, folk, not aggressive rock
- **Each song teaches one thing** — not a summary, a feeling

---

## Who Built This

Eric Tan — non-technical builder from Singapore. Violin diploma. Church singer. Directs AI tools to build production apps without writing code.

This project was built entirely through AI-directed development: Claude Code handled all the code, research, and lyric writing. Eric directed the vision, gave feedback, and made taste calls.

---

## Project Structure

```
app/                  Next.js app router pages
components/           React components
content/
  songs/              Song pipeline files
    master-tracker.md All 102 songs and their status
    batch1–8/         Research briefs, lyrics, Suno prompts per batch
    prompt-template.md Reusable two-phase research + songwriting prompt
    artist-palette.md  Genre and style preferences for Suno
    intention.md       Project intent and core principles
  brainstorm/         Lyric principles, Suno tips, audits
lib/                  Audio context, utilities, track data
plans/                PRD and Ralph task files
public/audio/         All 102 MP3 files (served by Vercel)
scripts/              Song generation scripts
```

---

## Running Locally

```bash
pnpm install
pnpm dev
```

Audio files are committed to `public/audio/` and served directly by Vercel. If you fork this repo, you'll need your own MP3s — the audio files are not included in this repository due to size.

---

## The Song Pipeline (for builders)

If you want to replicate this for a different content archive:

1. Set up an MCP server for your content source
2. Use `content/songs/prompt-template.md` as your research + songwriting prompt
3. Use `content/songs/artist-palette.md` as a template for genre preferences
4. Run batches through Claude Code (or any Claude agent)
5. Generate with Suno v5 in Custom Mode — 3 versions per song, pick the best
6. Add MP3s to `public/audio/` with slugs matching your track data

The two-phase approach (research first, songwriting second) is the key. Skipping research produces generic AI lyrics. Reading the actual source material produces songs with real detail and soul.

---

## Audio Files

All audio files must be in `public/audio/` and committed to git. **Never add `public/audio` to `.gitignore`.**

MP3s are served directly by Vercel from the `public/` directory. If they're gitignored, they won't be deployed and all songs will be silent in production.

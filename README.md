<p align="center"><img src="public/todocan.svg" alt="ToDoCan logo" width="80" /></p>

# ToDoCan

**A to-do list that turns what's on your mind into concrete next actions.**

Live demo: **[to-do-can.vercel.app](https://to-do-can.vercel.app)**

<!-- TODO: add a screenshot or short GIF: ![ToDoCan demo](docs/demo.gif) -->

## What it does

Type a thought like *"Tomorrow is my dad's birthday"* and ToDoCan suggests real actions: *"Buy a present for dad"*, *"Call dad to congratulate"*.

- **AI task generation** with Gemini: 1 to 7 verb-first todos, no filler like "make a plan", always in the language you typed in.
- **Drag-and-drop** reordering (dnd-kit) with smooth animations (Framer Motion).
- **Accounts and sync** via Supabase Auth, including password reset.
- **Light and dark mode**, small admin page.

## How the AI part works

`src/app/api/todos/ai/route.ts` is a Next.js route handler that:

1. Checks the user's Supabase session.
2. Lists the Gemini models the key can use and picks the best available one, falling back to smaller models if a call fails.
3. Sends a constrained system prompt plus two few-shot examples and asks for a JSON array only.
4. Parses the reply defensively (raw JSON, fenced code block, or the first `[...]` in the text) and retries with a slightly higher temperature if the result is empty.

## Tech stack

Next.js (App Router) · TypeScript · Tailwind CSS · shadcn/ui (Radix) · Supabase · Gemini API · Vercel

## Run locally

```bash
npm install
cp .env.example .env.local   # then fill in the values
npm run dev                  # http://localhost:3000
```

| Variable | What it is |
| --- | --- |
| `NEXT_PUBLIC_SUPABASE_URL` | Supabase project URL |
| `NEXT_PUBLIC_SUPABASE_ANON_KEY` | Supabase anon key |
| `GEMINI_API_KEY` | Google AI Studio API key (server only) |


# Relay — AI Chat Starter

A working Next.js app with a streaming chat interface powered by Groq (free, no credit card required).

## Run it locally

1. **Install dependencies**
   ```bash
   npm install
   ```

2. **Get a free API key**
   Go to https://console.groq.com/keys, sign up with email or Google, and generate a key.
   No credit card required.

3. **Add your key**
   ```bash
   cp .env.local.example .env.local
   ```
   Open `.env.local` and paste your key in place of `gsk-your-key-here`.

4. **Start the dev server**
   ```bash
   npm run dev
   ```
   Open http://localhost:3000

That's it — you should have a working chat with streaming responses.

## What's here

- `app/page.tsx` — the chat UI (sidebar, message list, input box)
- `app/api/chat/route.ts` — API route that streams responses from Groq
  (using Llama 3.3 70B; swap `GROQ_MODEL` in that file for other models)
- Conversations currently live in browser memory only (refreshing clears them)

## What's next (not built yet)

This is a functional core, not the full public app. To take it further:

1. **Database** — add PostgreSQL (Supabase or Neon work well) + Prisma to persist
   conversations and messages per user instead of in-memory state.
2. **Auth** — add Clerk or NextAuth.js so users can sign up/log in and their
   conversation history is theirs.
3. **Rate limiting** — cap messages per user/IP before opening this up publicly.
   Groq's free tier itself is capped at 30 requests/minute and 14,400/day
   across your whole app, so you'll want your own per-user limit well below that.
4. **Abuse prevention** — basic content moderation and a way to report/block,
   since this will be public-facing.
5. **Deploy** — push to GitHub, import into Vercel, add `GROQ_API_KEY` as
   an environment variable there too.

Happy to build any of these next — just say which one.

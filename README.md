# AI Document & Resume Studio

Features:
- 50+ resume themes with Tailwind-based renderer
- Letters and emails generator by scenario and tone
- Custom template upload (HTML with tokens like {{fullName}})
- ChatGPT-like chatbot for any topic
- Supabase-ready schema for storing profiles, resumes, letters, chats, templates

Setup:
1. Copy `.env.local.example` to `.env.local` and fill values:
```
NEXT_PUBLIC_SUPABASE_URL=
NEXT_PUBLIC_SUPABASE_ANON_KEY=
SUPABASE_SERVICE_ROLE_KEY=
OPENAI_API_KEY=
NEXT_PUBLIC_APP_URL=http://localhost:3000
```
2. In Supabase SQL editor, run `supabase/schema.sql`.
3. Optionally create Storage bucket `uploads` and restrict access.
4. Run the app:
```
npm run dev
```

Pages:
- `/login` login via magic link or Google
- `/resume` build resumes, select theme or use custom template, save
- `/letters` create letters by scenario
- `/emails` generate emails by purpose and tone
- `/templates` upload user templates
- `/chat` chat with the AI agent

Notes:
- For PDF export, client-side generation is provided in `src/lib/export.ts`. Server-side print-to-PDF via Puppeteer can be added later.
- The chat route streams from OpenAI; ensure `OPENAI_API_KEY` is set.

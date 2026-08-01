# askgeniebhai-runtime-lab

Isolated runtime laboratory. Zero dependency on the `askgeniebhai`
application, repository, or Vercel project. Reproduces (or rules out) a
`ReferenceError: __dirname is not defined` / `500 MIDDLEWARE_INVOCATION_FAILED`
failure seen on Vercel Edge Middleware in that separate project, using the
same dependency versions (`next@15.5.22`, `react@19.2.8`, planned
`@supabase/ssr@0.12.4` for Stage 3).

## Staged plan

Each stage is one commit, deployed and verified before the next is added.
Stop as soon as the failure first appears.

1. **Stage 1** (this ZIP): bare Next.js App Router app, TypeScript, nothing
   else. No middleware, no Supabase, no Tailwind, no auth, no env vars.
2. **Stage 2**: add `middleware.ts` with only `return NextResponse.next()`.
3. **Stage 3**: add `@supabase/ssr` client only — no auth calls, no
   redirects.
4. **Stage 4**: add authentication only (no authorization).
5. **Stage 5**: add authorization.

## Expected results

- Stage 1 fails → problem is Next.js 15.5.22 itself on this Vercel
  account/team.
- Stage 2 fails (Stage 1 passed) → problem is Edge Middleware itself.
- Stage 3 fails (Stages 1–2 passed) → problem is `@supabase/ssr@0.12.4`
  combined with this Edge Runtime.
- All stages pass → problem is specific to the `askgeniebhai` Vercel
  project's configuration/state, not these dependency versions.

## Setup after uploading to a new GitHub repository

```sh
npm install
npm run build   # verify locally first
```

No environment variables are required for Stage 1.

<!-- no-op: force a fresh build so NEXT_PUBLIC_SUPABASE_URL re-inlines after
     its Vercel env var correction (build-time inlining, not runtime read) -->

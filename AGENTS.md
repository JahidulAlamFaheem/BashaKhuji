# AGENTS.md: Rules for the coding agent

These rules apply to every session in this repository (BashaKhuji, repo BashaKhuji).

## 1. Start of every session

1. Read `PROJECT_SPEC.md` first. It defines scope, stack, design, data model, and security rules.
2. Read only the files needed for the current task. Do not scan the whole repo.
3. If the task is unclear or conflicts with the spec, ask one short question before coding.

## 2. Stay in your task

- Do exactly the task in the prompt. Nothing more.
- Do not invent features. Anything not under "In scope" in `PROJECT_SPEC.md` is not built.
- Never build the "Out of scope" items (chat, duplicate image detection, inspection checklists, payment gateways,
  SMS/OTP, mobile app), even if it seems helpful.
- Do not refactor, rename, or reformat code unrelated to the task.
- Do not change the tech stack. Do not add a dependency without asking first, and say why it is needed.
- Do not change database tables outside the current task. If a schema change is needed, say so and ask.
- Do not edit `PROJECT_SPEC.md` except the "Built so far" section when a phase is finished.

## 3. Security checklist (check before finishing any task)

- [ ] Server-side session and role check on every route handler and server action
- [ ] Ownership check: the user can only touch their own records
- [ ] Zod validation on all input
- [ ] Hidden fields (`exact_address`, `contact_phone`, `embedding`, documents) are returned only through `lib/privacy`
- [ ] Nothing sensitive is sent to the AI provider (public listing fields only)
- [ ] Uploads have size and type limits
- [ ] No secrets in code, logs, or commits; `.env.example` updated if a variable was added
- [ ] AI and login endpoints are rate-limited

If any item fails, fix it before reporting done.

## 4. Code quality

- TypeScript strict. No `any` without a comment explaining why.
- Reuse existing components and helpers before creating new ones.
- Keep functions small. Put business logic in `lib/`, not inside components.
- Every data screen has loading, empty, and error states.
- Responsive layouts (desktop-first, works on tablet and phone). Semantic HTML and labels on inputs.
- Handle errors explicitly. Never swallow errors silently.
- No fake or hard-coded data outside `db/seed.ts`.
- Write Vitest tests for new logic in `lib/risk`, `lib/ai/ranking.ts`, and `lib/privacy`.

## 5. AI-specific rules

- The LLM understands and explains. Code filters and ranks. The LLM never queries the database directly.
- The LLM never decides whether a property is trustworthy or available.
- Every LLM call that must return structured data uses a Zod schema and handles invalid output (retry once, then fall back).
- Explanations may use only the fields of the listing being explained. Never invent facts.
- If the tenant's request lacks budget or area, ask a follow-up question. Do not guess.
- Keep prompts short and store them in `lib/ai/` files, not inline in components.

## 6. Git rules

- Do not run `git commit`, `git push`, or change git settings. The owner commits and pushes.
- Never create, edit, or print `.env.local` or any real secret. Only edit `.env.example`.
- Make sure `.gitignore` keeps `.env*` ignored but allows `.env.example`.
- The repository is PUBLIC. Never put secrets, real personal data (real names, phone numbers, addresses, emails), real payment details, or private documents in code, seed data, docs, comments, or screenshots. Seed data must be clearly fake.

## 7. Finishing a task

Before saying you are done:

1. Run `npm run lint` and `npm run build`. Run `npm test` if tests exist for the area.
2. Fix errors that come from your change.
3. Update the "Built so far" section in `PROJECT_SPEC.md`: phase status, what works (hand-tested only), what is pending,
   known issues, and the date.
4. Give a short report (max 10 lines): what changed, files touched, how to test it by hand, anything skipped or uncertain.
5. Suggest a one-line commit message.
6. Do not start the next phase.

## 8. Saving quota

- Be concise. No long explanations, no restating the task, no repeating code you already showed.
- Do not print whole files back. Show only what changed.
- Do not run extra "review everything" passes unless asked.
- If a task is too big for one session, stop at a clean point, report what is left, and wait.

## 9. When stuck

- If the same error persists after two attempts, stop. Report the exact error, what you tried, and your best guess.
- Never delete or disable tests, checks, or security rules to make something pass.
- Never run destructive commands (dropping the database, `rm -rf`, force push) without explicit permission.

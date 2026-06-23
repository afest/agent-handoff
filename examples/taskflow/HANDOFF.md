<!--
A filled-in example for a fictional project "taskflow" (a small team task-tracker SaaS).
Nothing here is real — it shows the shape of a good project handoff.
This is also the single-project layout: one HANDOFF.md at the repo root, no index needed.
-->

# Handoff taskflow — entry point for a new chat

> If you're a fresh session and the user said "let's continue taskflow" — read this
> file in full, then act on "Open questions / what's next".

## Snapshot — 2026-06-23

Auth and the board view are done; this session was about billing. Wired Stripe
Checkout for the Pro plan and the webhook that flips `org.plan` on
`checkout.session.completed`. Tested with the Stripe CLI against a local webhook —
upgrade works end to end. Downgrade / cancellation is **not** handled yet.

Also rewrote the empty-state copy on the board (was three different voices), and
split the onboarding flow into 3 steps — but the step-3 copy is still a draft.

## Open questions / what's next

1. **Cancellation flow** — on `customer.subscription.deleted`, do we downgrade
   immediately or at period end? Lean toward period end. → decide, then record in
   `docs/billing.md` and implement the webhook branch.
2. **Onboarding step 3 copy** — current draft feels flat. Needs the "invite your
   team" call-to-action to actually sell it. → rewrite, update `app/onboarding/step-3.tsx`.
3. **Seat limits** — Free plan should cap at 3 members. Not enforced anywhere yet.
   → decide where to gate (invite endpoint vs UI), implement.
4. **Webhook idempotency** — Stripe can resend events. We don't dedupe yet; a
   double `checkout.session.completed` would be harmless now but won't stay that
   way once we grant credits. → add a `processed_events` check.

## Locked in last session

- `app/api/stripe/webhook/route.ts` — new; handles `checkout.session.completed`,
  sets `org.plan = 'pro'`.
- `lib/stripe.ts` — Checkout session creation for the Pro plan.
- `app/board/empty-state.tsx` — copy rewrite, single voice.
- `app/onboarding/` — split into step-1/2/3; step 3 copy is a draft (see Q2).
- `docs/billing.md` — started; has the upgrade flow, missing cancellation.

## Decisions NOT to reopen

- **Stripe, not Paddle** — chosen for the cleaner test story and existing account.
- **Plan stored on `org`, not `user`** — billing is per-workspace, not per-seat-owner.
- **Webhook is the source of truth for plan state**, never the client redirect —
  a user closing the tab after payment must still get upgraded.
- **No annual plans in v1** — monthly only until there's demand.

## Where to find context

| File | What's inside |
|---|---|
| `docs/billing.md` | Upgrade flow (done), cancellation (TODO), plan→feature map |
| `lib/stripe.ts` | Checkout + (future) portal session helpers |
| `app/api/stripe/webhook/route.ts` | Webhook handler, event → state mapping |
| `AGENTS.md` | Stack, conventions, "don't deploy without my command" |
| `docs/data-model.md` | `org`, `user`, `membership`, `task` tables |

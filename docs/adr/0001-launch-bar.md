# Launch bar for the first private go-live

Trailbook's first Launch is private friends only: hosted Supabase + Vercel, working magic-link and Invite email (Supabase built-in), and a small product bar so New members aren't dropped into a rough app. Custom domain comes later.

**Must ship with Launch:** production hosting and Auth redirects on the Vercel URL; Owner provisioned by hand; Invite → first login works end-to-end with Supabase built-in email; Owner sets display name on Invite (stored on the invitation, passed into Auth metadata; Member can edit later); Resend from Waiting (pending Invite) and from Members who never finished first login; New-member-facing copy with no hardcoded personal names; empty hikes/photos that explain what to do; basic app `loading`/`error` UX; hosted Auth templates pasted from the local invite/magic-link HTML; a post-deploy smoke checklist run once (including both Resend paths).

**Resend rules:** Owner-only; reuse stored display name; refresh pending Invite expiry (+7 days) including expired pending rows; one Invite row per email; surface Supabase send errors plainly; Cancel still abandons a pending Invite. On Members, show Resend when `last_sign_in_at` is null; hide after first sign-in.

**Human deploy steps (with smoke):** hosted Supabase + Vercel; env vars; `db push` (never reset/seed prod); disable public signup + `before_user_created` hook; paste Auth templates; Site URL / redirects; provision Owner; `OWNER_ROUTE_SECRET`; smoke including both Resend paths.

**Explicitly not Launch-blocking (post-Launch backlog):** thumbnails / `next/image`, HEIC, `/members/[id]`, E2E suite, CI, custom domain, SMTP unless built-in email fails, deep Invite-email redesign, safe-area polish unless it blocks your phone.

Sequence: finish the must-list locally, then deploy, then smoke. Do not ship a raw production without that bar.

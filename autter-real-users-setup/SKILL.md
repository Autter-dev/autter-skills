---
name: autter-real-users-setup
description: >-
  Set up Autter's real-users features in a web app end to end and check each
  step: install or upgrade the Runtime browser SDK for the app's framework,
  initialise it so it sends behaviour steps, name three to five goals with
  trackGoal, wire consent to the existing cookie banner, point the user to the
  test account the product walk signs in with, set the preview and production
  address settings, then verify. Use after or together with autter-runtime-setup,
  when the user wants Autter to learn how people use the app, walk their pull
  requests the way real visitors do, or compare a pull request with production.
metadata:
  version: "1.0.0"
  author: autter
  tags: [autter, runtime, browser, behaviour, goals, consent, product-walk, journeys, setup]
---

# Autter real-users setup

This skill sets up what Autter needs to learn from real visitors and to walk
pull requests the way they use the app:

- **Behaviour steps** from `@autter/runtime-browser`: one per page change, with
  nothing anyone typed.
- **Goals** you name with `trackGoal`, so journeys can end in a goal.
- **Consent**, if the app asks for it.
- A **test account** the walk signs in with.
- The **preview** and **production** address settings.

What Autter does with them is on the docs page
https://autter.dev/docs/runtime/how-people-use-your-app and
https://autter.dev/docs/features/product-walk. The same steps, for a person,
are at https://autter.dev/docs/guides/test-real-users-features.

Run the steps in order. After each one, run its check. Do not go on until it
passes or you have told the user why it cannot pass yet.

## Rules

- **Never commit a secret.** No key, password, token or TOTP seed goes into
  source, `.env` files that get committed, tests, comments, logs or chat.
  Refer to variables by name.
- **Never sign up on production.** Never create an account, order, message or
  any record on the live site to test a goal. Test only against a local run,
  a staging site or a preview that the user names.
- **Never invent credentials.** Do not make up a test account or password.
  The user creates the account and stores its values (Step 5). You only
  write variable names.
- **Ask the user for every decision.** These are theirs: the consent policy,
  which goals matter, the production address, whether signed-in flows may be
  compared with production. Propose, then wait for a yes.
- **Do not claim support from a version string.** Check what npm publishes
  (`npm view <package> version`) and the installed version in the lockfile.
  If a version this skill names is not published yet, say the step is pending
  that release and do not wire code that needs it.
- **Do not push, deploy or open a pull request** without the user's go-ahead.
- **Do not remove existing analytics or consent code.** Autter is additive.
- Telemetry goes to `https://otlp.autter.dev`, or to a self-hosted ingester
  URL the user gives you. Never to another endpoint.

## Step 0: Read the repository and ask the decisions

Before you edit anything, find out:

1. Which apps run in a browser, and their framework (React or Vue SPA,
   Next.js, static site, other).
2. Whether `@autter/runtime-browser` or `@autter/runtime-next` is already
   installed and initialised. If the app has no Runtime setup at all, run
   `autter-runtime-setup` first, or follow it for the browser part, then come
   back.
3. Whether the app has a cookie or consent banner. Search for `cookie`,
   `consent`, `gdpr`, `onetrust`, `cookiebot`, `osano`, `termly`.
4. Whether the repository already has test credentials by name (`.env.example`,
   seed or fixture files, test setup). Read names only.
5. The hosting platform, from `vercel.json`, `netlify.toml`, `wrangler.toml`,
   `render.yaml`, workflow files, and whether pull requests get preview
   deployments.
6. Whether the ingester is Autter cloud or self-hosted.

Then ask the user once, in one message:

- Which three to five goals to track (you propose them in Step 3).
- Whether visitors must consent before usage data is collected. If there is
  a banner, ask whether it should control this.
- Whether they have, or will create, a test account for the walk (Step 5).
- The production address, if they want the walk compared with production.

Wait for the answers. If they are not there yet, do the steps that do not need
them and mark the rest as waiting.

## Step 1: Install or upgrade the SDK

Pick the package for each browser app.

| App | Package | Minimum |
| --- | --- | --- |
| React, Vue, Svelte, Angular, any SPA, static site | `@autter/runtime-browser` | 1.12.0 |
| Next.js | `@autter/runtime-next` (it brings `@autter/runtime-browser`) | 1.13.0 for consent; it needs `@autter/runtime-browser` 1.12.0 or later |

1. Run `npm view @autter/runtime-browser version` and, for Next.js,
   `npm view @autter/runtime-next version`. Compare with the minimums.
2. If the minimum is published, install it with the repository's package
   manager (look for `package-lock.json`, `pnpm-lock.yaml`, `yarn.lock`,
   `bun.lockb`). Do not switch package managers.
3. If the minimum is **not** published (today this can be `@autter/runtime-next`
   1.13.0), install the newest published version, skip the consent code that
   needs it, and report consent as pending that release.
4. **Self-hosted ingester:** it must be 1.22.0 or later, and it must be
   upgraded before the browser SDK is deployed. Ask the user which ingester
   they use. Older ingesters count each step as a usage event and store no
   step.

**Check.** The installed version, read from the lockfile or
`node_modules/@autter/runtime-browser/package.json`, is at or above the
minimum. For Autter cloud or a self-hosted ingester, also run:

```bash
curl -s "https://otlp.autter.dev/v1/compat?features=browser-behavior&sdk=@autter/runtime-browser@<installed version>"
```

Use the user's ingester URL instead of `otlp.autter.dev` when it is
self-hosted. `browser-behavior` must show `"available": true`.

**On failure.** `"available": false` or a 404 means an ingester older than
1.22.0. Tell the user to upgrade it first. Do not deploy the new SDK to
production until they have.

## Step 2: Initialise it so steps are sent

Behaviour steps are on by default. You do not add code to send them. Reuse
the existing `initAutterBrowser` call. If there is none, add one:

```ts
import { initAutterBrowser } from "@autter/runtime-browser"; // Next.js: "@autter/runtime-next/client"

initAutterBrowser({
  endpoint: "/api/autter-runtime", // the existing relay route, or a client-key endpoint
  service: "web-app",
  release: "<the commit SHA the app already reports>",
});
```

Keep the endpoint, key kind and relay the app already uses. Do not add a
client key to the browser if a relay exists. Do not set `captureBehavior` or
`behaviorSampleRate` unless the user asks. Set them only for a reason the
user states, such as sampling a very busy site (`behaviorSampleRate: 0.25`).

**Check.** Run the app locally or on staging. With a browser tool, open it,
click through two pages, hide the page (switch tab), and read the POST
requests to the endpoint. Without a browser tool, ask the user to do this in
the browser's Network tab. Success looks like `track_event` events named
`autter:step`, each with `from`, `to`, `dwell`, `actions`, `viewport` and `n`
in its context, and no text, query strings or ids in `from` or `to`.

**On failure.**

- A `console.error` from the tracker names a missing `endpoint` or `service`.
  Set it.
- No `autter:step` events: the SDK may be older than 1.12.0 (Step 1), the app
  may use a hash-only router (`/#/orders`), which sends only the first and
  last step, or `captureBehavior` may be `false`.
- A route with an id in it: the SDK templates routes on its own. If an id
  still shows, the SDK is older than 1.12.0.

## Step 3: Name three to five goals with `trackGoal`

A goal is something a visitor finishes. Autter matches a goal to a journey's
last page by name (a goal `checkout_completed` and a last page `/checkout/success`),
so name goals after what the visitor achieves.

**Pick goals from the code.** Search for where these succeed, not where they
start:

- **Sign-up:** the success branch of the sign-up handler or the page shown
  after it (`signup`, `register`, `onboarding`).
- **Purchase or upgrade:** the success handler of checkout or billing
  (`checkout`, `order`, `subscribe`, `payment_succeeded`, a `/success` or
  `/thank-you` route).
- **The core action:** what the product is for. Creating a project, sending a
  message, saving a document, booking a slot, finishing a lesson.

Propose three to five. Show each with its file and the line you will change,
and wait for the user to approve the list. They decide which goals matter.

**Add the call** in the success path, after the outcome is known:

```ts
import { trackGoal } from "@autter/runtime-browser"; // Next.js: "@autter/runtime-next/client"

trackGoal("signup_completed");
trackGoal("checkout_completed", { plan: "pro" });
```

Rules:

- A name is 1 to 80 letters, digits, `_`, `.` or `-`. Any other name is
  ignored with one `console.warn`. Use `snake_case`.
- Name it for the result: `checkout_completed`, not `click_buy`.
- Call it once per success, never on a click or on page load.
- Props hold no personal data: no email, name, id, token or free text.
- Goals are usage events, so consent (Step 4) holds them too.
- Names that start with `autter:` are reserved. Do not use them.
- If the app already has analytics events, do not replace them. Add
  `trackGoal` beside them.

**Check.** On a local run or staging, do each goal's action once. The POST
payload has a `track_event` named `goal:<name>`, for example
`goal:signup_completed`. Never do this on production.

**On failure.** No event: the call is not reached (success branch not run),
the name is invalid (look for the `console.warn`), or consent is `required`
and not granted yet (Step 4).

## Step 4: Wire consent to the existing banner

Only if the user said visitors must consent. If the app has **no** consent
requirement, leave `consent` at its default (`"granted"`) and go to Step 5.

If the app has a banner:

1. Set `consent: "required"` in the existing `initAutterBrowser` call. Usage
   events (`trackEvent`, `trackGoal`, steps) and the session start are then
   held in memory. Errors, failed requests and timings are sent at once.
2. Call `grantConsent()` where the banner records acceptance, and
   `revokeConsent()` where it records a decline or a withdrawal.
3. A grant lasts for the tab's session. When the banner reads a stored
   choice on page load, call `grantConsent()` if that choice is accepted.
4. Use the import for the framework:

```tsx
// Next.js, needs @autter/runtime-next 1.13.0
import { grantConsent, revokeConsent } from "@autter/runtime-next/client";
```

```ts
// Any other app
import { grantConsent, revokeConsent } from "@autter/runtime-browser";
```

In Next.js, never import them from `@autter/runtime-browser`. Use
`@autter/runtime-next/client`. If `@autter/runtime-next` 1.13.0 is not
published, leave consent unwired, and tell the user usage data is held
(if you already set `"required"`) or collected (if you did not) until it is.
Do not set `"required"` without the means to release it.

If the app has a requirement but **no banner**, do not build one. Tell the
user, and leave the default. A banner is their decision.

**Check.** In a private window with the Network tab open:

1. Load the app and click through two pages without touching the banner. No
   `autter:step` or `goal:` events leave. Errors still do.
2. Accept. The held events are sent, and later ones as they happen.
3. In a new private window, decline. No usage events are sent.

**On failure.** Events leave before consent: `consent: "required"` is not in
the `initAutterBrowser` call that runs (in Next.js, the one from
`@autter/runtime-next/client`). Nothing after accepting: `grantConsent()` is
not called, or a new tab needs its own call.

## Step 5: The test account for walks and journey checks

The product walk signs in only with a stored test account. It also uses it
for journey checks and, if the user turns it on, for signed-in flows in the
comparison with production. The walk never signs up on a preview, and never
on production.

The account lives in the repository's **Environment variables** tab in Autter
(its boot env). Use these names exactly:

| Variable | Meaning |
| --- | --- |
| `TEST_EMAIL` or `TEST_USER` | The test account's sign-in name |
| `TEST_PASSWORD` | Its password |
| `TEST_TOTP_SECRET` | Optional: the authenticator seed or `otpauth://` link of a test account that needs a code |
| `TEST_PHONE` | Optional: the phone number sign-in asks for |

What you do:

1. If the app has no sign-in, skip this step and say so.
2. Add the **names** (no values) to `.env.example` or the repository's
   existing equivalent, only if that file exists and the names are not there.
3. Tell the user, in plain words: create a test account on a site that is
   safe to read with (staging, or a dedicated account on production that
   they create themselves), then open the repository's **Environment
   variables** tab in Autter and add the variables above. Name the page; do
   not ask them to paste values to you.
4. Never read, print or log the values. Never put them in a file in the repo.
   Never create the account yourself. There is no tool for this step: only the
   user can store the values.

**Check.** Ask the user to confirm the variables are in the tab. You cannot
read them, and you should not try.

**On failure.** If the user cannot create a test account, note that the
walk then signs in only through its own sign-up on the sandbox, and that
signed-in flows are not compared with production.

## Step 6: Preview and production addresses

These are settings in the Autter dashboard, **Settings → Pipeline**, in the
**Product walk** group. Owners and admins can change them. There is no
tool for them, so tell the user what to set and why. You propose values from
the repository. The user confirms.

| Setting | Set it when | Value |
| --- | --- | --- |
| **Where the walk runs** | Pull requests get preview deployments and the user wants the walk on them | **The PR's preview deployment first** |
| **Preview address pattern** | The host does not send deployments to GitHub | An `https://` address with `{pr}`, `{branch}`, `{sha}` or `{sha7}`, such as `https://pr-{pr}.preview.example.com` |
| **Production address** | The user wants the walk compared with production, and the site has no journey check yet | The live site, such as `https://app.example.com` |
| **Compare signed-in flows with production** | The test account exists (Step 5) and the user agrees | On |

Notes for the agent:

- Vercel, Cloudflare Pages, Render and GitHub workflows send deployments to
  GitHub, so they need no pattern. Netlify sends them when its GitHub app is
  installed.
- A pattern must start with `https://`, have no port, query, fragment,
  user name or password, keep the last two parts of the host fixed, and not
  point at a private host or an IP address. Placeholders go only in the first
  parts of the host and in the path.
- `{branch}` is written in lower case with runs of other characters turned
  into one dash. Vercel shortens long branch addresses with a code of its own:
  for Vercel, prefer GitHub deployments, or use `{pr}` or `{sha7}`.
- The production address must use `https`, be a public host name, and have no
  port, query, password or placeholders.
- Take the production address from the user, not from a guess. Candidates in
  the repo: `homepage` in `package.json`, a `CNAME` file, host config. Show
  them and ask.
- Leave **Compare with production** at its default (on), and the other walk
  settings at their defaults.

**Check.** Ask the user to open a pull request, then read the Walkthrough
tab's **How we ran it**. It says where the walk ran and, if production was
compared, "Compared with production at <host> on desktop and phone.".

**On failure.** The same place says why the sandbox was used instead, or why
production was not compared: no preview, a failed deployment, a private or
non-`https` address, a login in front of the preview, an invalid pattern, no
production address, an unusable production address, or a start page that does
not answer.

## Step 7: Verify the whole setup

Run these in order and report each as passed, pending or failed:

| Check | Passed when |
| --- | --- |
| SDK installed | Lockfile version is at or above the minimum (Step 1) |
| Ingester ready | `browser-behavior` is `available` (Step 1) |
| Steps sent | `autter:step` events appear in the payload (Step 2) |
| Goals sent | `goal:<name>` appears for each approved goal on staging or local (Step 3) |
| Consent | Held before accept, released after, dropped after decline (Step 4), or not required |
| Test account | The user confirms the variables are stored (Step 5), or there is no sign-in |
| Walk settings | The user confirms the settings (Step 6) |

Two things cannot be checked today. Say so and do not claim them:

- **Rollups.** Autter adds up each finished UTC day shortly after midnight UTC.
  It does not use journeys, device shares or visitor groups until it has at
  least 100 sessions with steps, at least 7 days of data, and steps from at
  least half of the started browser sessions. A journey or group also needs
  at least 5 sessions. Until then the walk behaves as it did before. This is
  expected.
- **The walk's use of them.** The user checks it on a pull request after the
  data is there: devices, "Tried by", journeys **From real traffic**, and the
  app map's **Screens** section. Point them to
  https://autter.dev/docs/guides/test-real-users-features.

## Step 8: Record the convention

If the repository has `CLAUDE.md`, `AGENTS.md` or a Cursor or Copilot rules
file, and it has an `autter-runtime:begin` / `autter-runtime:end` block, add
two lines inside the block, and edit nothing else in the file:

- New completed outcomes call `trackGoal("<name>")`, named for the result, with no personal data.
- Anything that collects usage data respects the consent banner: do not add a second collector that bypasses `grantConsent()`.

Without that block, ask before you create or change an instruction file.

## Hand-off

End with a short report:

- What you changed, by file.
- The goals you added, with their names.
- The result of each check in Step 7: passed, pending (and what it waits
  for), or failed.
- Anything pending a release: for example `@autter/runtime-next` 1.13.0.
- **What only the user can do:**
  1. Upgrade a self-hosted ingester to 1.22.0 before deploying the SDK.
  2. Store the test account's variables in the repository's **Environment
     variables** tab in Autter.
  3. Set the walk's preview and production settings in **Settings → Pipeline**.
  4. Decide the consent policy and connect or add a banner, where there is none.
  5. Review, merge and deploy. Then wait for the first day's rollup and the
     data thresholds in Step 7, and run the checklist at
     https://autter.dev/docs/guides/test-real-users-features.

## Privacy, in one paragraph

A step holds route templates, the last control used, time and counts as
ranges, and a device class. It never holds text, input values, query strings,
hashes, ids, who the user is, or the user agent. Autter keeps steps for 30
days and the daily sums for 90 days. The user can stop it with
`captureBehavior: false`, or stop the daily sums with the setting **Learn how
people use the app** (**Settings → Pipeline**, **Execution stages →
Runtime**). Autter's own browsers (`AutterWalk/1.0`, `AutterSyntheticCheck/1.0`)
and WebDriver browsers are left out of sessions, goals and steps.

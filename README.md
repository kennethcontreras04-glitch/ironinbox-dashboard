# IronInbox

IronInbox helps security reviewers at small organizations spot and investigate suspicious email without deciding by hand which messages might be phishing or social engineering. It connects read-only to Gmail and Microsoft Outlook mailboxes, scores each message with explainable signals, and lets analysts review flagged email, open incidents linked to the original message, and export reports.

It is a React dashboard backed by Azure Functions, built for FIU CIS 4951 (Capstone II). The project only connects dedicated project mailboxes and controlled test messages sent between team members; personal email accounts and unrelated correspondence are out of scope.

## Features

- **Sign-in and mailboxes:** Continue with Google, Continue with Microsoft, email sign-in through Supabase, or a username and password. Connect several Gmail and Outlook mailboxes and pause, resume, reconnect or disconnect each one.
- **Detection:** every message gets a 0–100 risk score with the reason for each point (failed authentication, lookalike domains, display-name spoofing, deceptive or IP links, risky attachments, Gmail spam verdicts, business-email-compromise requests).
- **Flagged Emails and Inbox:** review flagged messages, see why they were flagged, release safe ones and re-flag released ones.
- **Keyword Monitoring:** emails containing a monitored keyword are flagged and labelled "Keyword match", separately from risk.
- **Incidents:** turn a flagged email into an incident that keeps a copy of the email's evidence and links back to it, with guided questions for documenting what happened.
- **Dashboard, notifications and reports:** threat statistics that match the underlying emails and incidents, a notification bell, and PDF report export.
- **Settings:** Strict / Balanced / Relaxed risk sensitivity with a live count of how many synced emails it flags.
- **Roles:** Admin, Manager and Viewer, stored and checked on the server. New accounts start as Admin of their own workspace. Managers can review email and manage monitoring; Viewers have read-only access, and a Viewer demo account sees a synthetic demo workspace.

## Run locally

Use Node 22.16+:

```sh
npm ci
npm --prefix api ci
```

Copy `.env.example` to `.env`. Configure encryption, a private Blob Storage container, and the email providers you want to use. Register `http://localhost:5000/api/gmail/callback` with Google and `http://localhost:5000/api/outlook/callback` with Microsoft, both as web callbacks. For email sign-in through Supabase, also set `SUPABASE_URL` and `SUPABASE_PUBLISHABLE_KEY` (the publishable key only, never the service-role key). `IRONINBOX_ALLOWED_ORIGINS` optionally lists extra comma-separated origins, such as preview deployments, that may call the API. Start these in separate terminals:

```sh
npm run api
npm run dev
```

See [AZURE_DEPLOYMENT.md](AZURE_DEPLOYMENT.md) for provider registration and deployment steps. Azure Static Web Apps builds `dist` and deploys `api`. The local `server/index.mjs` is a development adapter for the same handler. Secrets belong in backend settings, never frontend code or GitHub.

## Account flow

- Continue with Google, Continue with Microsoft, sign in with Supabase, or create an account with username/password. Each login identity receives a persistent internal IronInbox user ID.
- Social login asks only for identity/profile access. The Account page then offers monitoring of that address or a different Gmail/Microsoft mailbox. Username/password users are prompted to add a mailbox.
- Add multiple mailboxes of either provider. Each connection has its own identity, encrypted tokens, messages, monitoring flag, and sync timestamp.
- Pause, resume, reconnect, or disconnect one mailbox without changing the app login. Signing out removes only the browser session; connections and reviews persist.
- Identity records use provider subjects, never email matching. Google login, Microsoft login, and password login create separate IronInbox users unless a future explicit login-linking flow is implemented. Connecting a mailbox does not add it as an alternative app-login method.

## How detection works

Each message gets a risk score from 0 to 100, and each point comes from a named signal shown to the analyst. Technical evidence carries most of the weight; wording is capped, so an email needs at least one technical warning sign (for example a DMARC failure, a lookalike domain, a link that hides its destination, or a dangerous attachment) to be flagged at the default sensitivity. SPF and DKIM failures only count when DMARC does not pass, so forwarded and mailing-list mail is not penalized, and common click-tracking links are not treated as deceptive.

An email is flagged when its score reaches the sensitivity threshold: 30 (Strict), 40 (Balanced, the default) or 55 (Relaxed), adjustable in Settings. Monitored keywords never change the risk score; when "Flag the email" is on, a match flags the email as a "Keyword match" that is counted separately from threats. An analyst's review always overrides the automatic decision.

The rules live in `api/src/classify.mjs`. Microsoft Graph does not label receiver-trusted authentication verdicts, so Outlook authentication results are reported as unknown and never earn a trust discount.

## Monitoring and data

The latest 50 inbox messages per mailbox are classified. Sync runs while the app is open or when manually requested; scheduled background monitoring is not implemented. Gmail uses batches of ten and Microsoft batches of five. Review decisions persist and message IDs include the owning mailbox ID. Attachment metadata is inspected, not attachment contents. Outlook messages with more than four attachment pages fail that sync rather than being silently treated as fully scanned.

Mailbox tokens, messages, detection settings and incidents are stored encrypted per user. Existing unexpired Gmail sessions migrate on first use into the persistent user model, preserving their tokens, messages, and reviews. Expired sessions cannot be recovered automatically. Monitoring wipe removes all connections and monitoring records for the user, across browsers; it retains the IronInbox login account and does not revoke provider consent. Stars/read markers and some preferences remain browser-side.

## Security

- User roles are stored with each account and checked on the server before email data is returned or a restricted action is allowed, so changing the role in the browser has no effect. Mailbox ownership is also checked on every request, so a user cannot read or change another user's mailboxes or emails.
- Demo accounts are read-only and cannot connect real mailboxes.
- OAuth sign-in uses PKCE and single-use, browser-bound state. Sessions expire, and signing out ends the session.
- Username/password accounts use salted scrypt hashes and a limit of ten attempts per username per fifteen minutes, shared across registration and login.
- The hosted site sends Content-Security-Policy, X-Frame-Options and Permissions-Policy headers (`public/staticwebapp.config.json`), in addition to HTTPS, Referrer-Policy and X-Content-Type-Options.
- Only the Supabase publishable key is used; the service-role key is not in the client or the repository.

## Checks and results

```sh
npm run lint
npm run build
npm run test:api                 # 83 backend tests
npm --prefix api run eval        # detection and false-positive rates
```

Backend tests mock provider responses; live provider consent must be verified separately with test accounts. All entry points share `api/src/handler.mjs`, the provider adapters in `api/src/providers.mjs`, and the classifier in `api/src/classify.mjs`.

Final results against the targets set in the semester plan:

| Measure | Target | Result |
|---|---|---|
| Suspicious test emails flagged | At least 90% | 14 of 15 (93.3%) on a held-out retest set |
| Normal test emails flagged by mistake | Under 10% | 0 of 20 (0%) on the same set (14% in Sprint 4) |
| Test emails retrieved and displayed | At least 95% | 40 of 40 (100%), Gmail and Outlook |
| Full workflow, email to incident to report | 3 runs in a row, no critical failure | 3 of 3 passed |
| Restricted actions and fields blocked for each role | 100% | Met: roles are checked by the server for every restricted request, covered by automated tests |

The detection results come from a set of emails that was not used to tune the rules; see [api/eval/RESULTS.md](api/eval/RESULTS.md) for details and how to rerun them. Those test emails were written for the test rather than collected from real mail, so real-world rates may differ.

## Known limitations

- Password recovery, password changes, MFA for password accounts, and login-method linking are not implemented.
- The Google app is in testing mode with the restricted `gmail.readonly` scope; public release would require Google verification and a security assessment.
- Detection phrases are English-only, and an attacker-owned domain that passes authentication with no warning signs is not caught.
- Attachment sandboxing and inviting other users are not implemented and are listed as future work.

## Team

Ashley Arias (Product Owner and team lead), Kenneth Contreras, Camilo Diaz, Carlos Garcia and Daniela Iglesias. FIU CIS 4951, Capstone II.

AI assistance: Claude (Anthropic) was used for code review, test suggestions, and editing. All code, results, and claims were reviewed and verified by the IronInbox team.

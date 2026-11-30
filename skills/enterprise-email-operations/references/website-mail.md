# Website mail implementation

Research baseline: **2026-11-27**. Recheck linked documentation against the installed release, tenant and account. Treat examples as unexecuted designs. Follow the main skill for authorization, ownership, DNS planning and operational handoff.

## 1. Select the route

Keep human correspondence at an approved business mailbox provider, such as the customer's applicable Zoho Mail or Microsoft 365 edition. Use a separately authenticated transactional stream for website notifications. Retain existing working mailboxes. Do not assume global Microsoft OAuth integrations support China-operated tenants.

Display a readable address and `mailto:sales@example.com`, with a copy option and selectable-text fallback. [Mailto opens a configured email handler](https://developer.mozilla.org/en-US/docs/Web/HTML/Reference/Elements/a); it does not send anything. Clipboard access can fail. Never count a click as a received inquiry.

### Transactional provider selection

Supplement checked **2026-11-30**; this does not redate the rest of this reference. This comparison covers notifications after a website form submission. For inquiries arriving directly at a human mailbox, first assess that mailbox's notifications, rules or supported automation.

Retain an existing sending service if it passes acceptance. All three candidates support API and SMTP sending; choose by the deployed runtime, existing operations, account eligibility, data requirements and expected recipient volume. Alibaba Cloud DirectMail is a separate product from Alibaba Mail human mailboxes.

| Candidate | Evaluate when | Sending-price reference, checked 2026-11-30 | Production and quota conditions |
|---|---|---|---|
| Resend | A low-volume website needs a straightforward developer integration. | Free: 3,000 emails/month and 100/day. Pro: USD 20/month including 50,000 emails. | Verify the sending domain; no separate production-approval step. Mainland eligibility, payment and connectivity still need verification. |
| Amazon SES | The customer already operates AWS and can maintain its regional identities, permissions and delivery-event integration. | À la carte: USD 0.10/1,000 outbound emails. Essentials: USD 0.16/1,000 in the lowest volume tier. | New accounts start in a sandbox per AWS Region; only verified recipients or the mailbox simulator, up to 200 messages/24 hours and 1/second. Request production access for arbitrary recipients. |
| Alibaba Cloud DirectMail, China site | The customer already uses Alibaba Cloud and prefers domestic procurement and RMB billing. | Pay as you go: CNY 2/1,000 emails. Each main account has 2,000 free emails in total, at most 200 free/day. | Verify the sending domain/address. Initial sending quota is 2,000/day, subject to reputation; buying a resource package does not raise it. |

Prices above are dated base sending references, not total project costs; taxes, application hosting/storage, data transfer and optional features may add charges. Recheck the selected account and plan before purchase.

Sources and billing boundaries:

- **Resend:** [pricing](https://resend.com/pricing), [account quotas](https://resend.com/docs/knowledge-base/account-quotas-and-limits), [production access](https://resend.com/docs/knowledge-base/does-resend-require-production-approval) and [regions/data residency](https://resend.com/docs/dashboard/domains/regions). Multiple To/Cc/Bcc recipients count separately. The free daily limit resets at midnight UTC; rejected over-quota emails are not queued or retried by Resend. Both sent and received emails consume the transactional quota. Sending-region selection does not change US storage of account data, including metadata, logs and API records.
- **Amazon SES:** [pricing](https://aws.amazon.com/ses/pricing/) and [sandbox/production access](https://docs.aws.amazon.com/ses/latest/dg/request-production-access.html). The current pricing page defaults new accounts and specified inactive account/region combinations to Essentials from July 21, 2026; verify the effective plan instead of assuming the à-la-carte rate. Attachments/data and optional features may add charges. New-customer credits depend on eligibility and expiry; do not promise a permanent free allowance. Sandbox sending to a fixed verified internal recipient can support an initial check; arbitrary visitor receipts require production access. Sender identities still require verification after sandbox removal.
- **Alibaba Cloud DirectMail:** [product and API/SMTP support](https://www.aliyun.com/product/directmail), [billing](https://help.aliyun.com/zh/direct-mail/billing-methods), [limits](https://help.aliyun.com/zh/direct-mail/product-overview/limits) and [resource-package FAQ](https://help.aliyun.com/zh/direct-mail/resource-package-faqs). Free allowance and sending quota are different limits. Accepted messages are billable even if subsequent delivery fails, except for documented platform-failure exclusions. Resource packages expire after six months and automatically fall through to usage billing when exhausted; low volume may not justify prepayment.

Estimate both daily peaks and monthly recipients: one inquiry notifying three salespeople plus one visitor receipt consumes four sends. At 25 such inquiries, Resend's free daily quota is exhausted. Default to internal notifications; enable visitor receipts only with verified abuse controls. Keep customer data in the inquiry store and send only necessary fields or a summary with an access-controlled record link.

Before implementation, record the chosen service, region, effective plan, quotas, approved spending scope and application sending/retry limits. Test actual server connectivity and recipient folder placement; geography alone is not delivery evidence. Do not automatically upgrade billing or switch providers after ambiguous acceptance. Use each provider's supported authentication, events and retry semantics; Resend-specific headers, webhook verification and deduplication windows below are not portable guarantees. Follow the shared persistence and acceptance requirements regardless of provider.

### Astro

Inspect `package.json`, the lockfile, adapter and deployed runtime before changing configuration.

- **Endpoint:** add a POST handler such as `src/pages/api/inquiries.ts`; use the matching server adapter and `export const prerender = false` when opting this route out of prerendering. Other pages may remain static.
- **Actions:** use `defineAction`, form acceptance and server-side schema validation. A page invoking an Action through an HTML form action must be rendered on demand. Preserve field values and accessible error feedback.
- **Static-only hosting:** use an independent serverless endpoint or approved hosted form backend with durable entries, export and failure handling. A static HTML upload cannot execute the endpoint. Never substitute a mailto form or browser-side SMTP/API secret.

Read [on-demand rendering](https://docs.astro.build/en/guides/on-demand-rendering/), [Actions](https://docs.astro.build/en/guides/actions/) and [API form routes](https://docs.astro.build/en/recipes/build-forms-api/). Keep secrets server-side; `PUBLIC_` variables are client-visible, and runtime access differs between adapters: [environment variables](https://docs.astro.build/en/guides/environment-variables/).

### WordPress

1. Configure a form that retains submissions. Verify Fluent Forms Entries, or pair Contact Form 7 with Flamingo; [CF7 alone does not store messages](https://contactform7.com/save-submitted-messages-with-flamingo/).
2. Configure one internal notification with the headers below. Check for duplicate notification rules and disabled storage.
3. Select one maintained mail integration. [WP Mail SMTP's Resend API mailer](https://wpmailsmtp.com/docs/how-to-set-up-the-resend-mailer-in-wp-mail-smtp/) is a documented route. Its complete logging, alerts and backup features include [Pro-only capabilities](https://wordpress.org/plugins/wp-mail-smtp/); inspect the actual edition.
4. Alternatively, follow [Resend's SMTP setup](https://resend.com/docs/send-with-wordpress-smtp): `smtp.resend.com`, port `465`, SSL, authentication enabled, username `resend`, password supplied as a securely stored Resend API key. This is not the human mailbox password.
5. Test entry persistence, provider records and failure recovery separately. [FluentSMTP](https://wordpress.org/plugins/fluent-smtp/) offers another maintained implementation, including supported OAuth/API connections, logs, manual resending and fallback. These features do not establish durable retries or duplicate prevention automatically.

[wp_mail returning true](https://developer.wordpress.org/reference/functions/wp_mail/) does not prove recipient delivery. If retries depend on [WP-Cron](https://developer.wordpress.org/plugins/cron/), account for its page-load trigger; configure dependable scheduling where required. Document manual daily reconciliation as a limitation when automatic recovery is absent.

## 2. Configure sender identity

For visitor `buyer@example.net`, use:

| Field | Internal notification | Optional visitor receipt |
|---|---|---|
| From | `Website <forms@mail.example.com>` | Same authenticated sender |
| To | Fixed `sales@example.com` | Validated visitor address |
| Reply-To | Validated visitor address | `sales@example.com` |
| Subject | Server-generated inquiry reference | Fixed receipt subject plus reference |

Validate email syntax, length and control characters; this does **not** establish address ownership. Never impersonate the visitor through From. Reject client-selected recipients, Bcc and raw headers. Escape content; default to no attachments. Prevent receipts from becoming arbitrary-address spam relays.

For Resend, REST uses `reply_to`; its Node SDK uses `replyTo`. Consult the [send API](https://resend.com/docs/api-reference/emails/send-email) and installed SDK types. Keep marketing traffic separately governed. Sender-domain verification does not create a human inbox.

## 3. Apply the Resend example carefully

Require a customer-owned account, verified sending domain and protected application credential. Resend states that [production approval is not required](https://resend.com/docs/knowledge-base/does-resend-require-production-approval). Do not invent a sandbox-removal procedure or guarantee mainland-China signup, billing or account eligibility; check current terms and actual access.

Add `mail.example.com` using the exact dashboard records. [Current DNS guidance](https://resend.com/docs/knowledge-base/how-do-i-avoid-conflicting-with-my-mx-records) allows CNAME-based sending configuration for some domains created after August 2026. Do not hardcode historical MX/TXT values. Preserve root-domain receiving MX; enabling Resend receiving is a separate decision.

Prefer an application-specific sending credential with available domain restrictions. Keep key values in approved secret storage, outside frontend bundles, chat and source control.

## 4. Persist before notifying

Commit the inquiry and outbox notification atomically, or verify an equivalent platform guarantee. Only then acknowledge receipt with a reference. A background Promise or process-local queue is insufficient.

- Enforce unique submission keys and payload fingerprints. Reject the same key with different content. Uniquely identify each intended notification.
- Freeze the outbound payload. Store attempt count, next attempt, worker lease, provider message ID and status timestamps. Claim jobs atomically across workers.
- Apply bounded backoff for transient failures; honor applicable `Retry-After`. Stop permanent authentication/domain/payload errors and alert an operator.
- Resend [idempotency keys](https://resend.com/docs/dashboard/emails/idempotency-keys) last **24 hours**. API uses `Idempotency-Key`; SMTP supports `Resend-Idempotency-Key`. Verify that the chosen integration actually supplies it. Beyond the window, reconcile ambiguous acceptance before resending or changing providers.
- Separate API-submission retries from the provider's recipient-delivery retries. A delayed webhook is not permission to create another email.

If storage fails, preserve input and show a retry/copy-address fallback without success. If notification fails after persistence, retain the inquiry for operator handling. Alert on stalled jobs and permanent failures through an independent channel.

## 5. Validate requests and events

Bound fields and body size, validate server-side, use shared rate limiting, trust only documented proxy headers, and apply appropriate origin/CSRF controls. CORS is not bot protection.

When using [Turnstile](https://developers.cloudflare.com/turnstile/get-started/server-side-validation/), validate tokens server-side and check expected hostname/action. Tokens expire after 300 seconds; replay detection is eventually consistent, so retain database idempotency. China-domain widgets require their documented Siteverify domain, not a switch inferred from visitor location.

[Verify Resend webhooks](https://resend.com/docs/webhooks/verify-webhooks-requests) against the raw body, signing secret and timestamp using supported libraries. Persist and deduplicate `svix-id`; associate provider message IDs. Acknowledge after durable processing, tolerate reordered events, and avoid regressing delivered/complaint facts. Return failure when persistence fails so retries remain possible.

## 6. Record acceptance honestly

Start each check as **NOT_RUN**. Attach sanitized evidence, timestamp, observer and remediation owner:

- Mailto/copy works or degrades clearly on desktop/mobile.
- Valid submission creates one durable inquiry and notification; repeated/concurrent requests do not duplicate them.
- Invalid input, forged bot tokens and rate-limit tests cause no unauthorized messages.
- Provider outage preserves entries; retries, ambiguous timeouts and expired idempotency windows recover safely.
- Forged/repeated/reordered webhooks are handled correctly; queue failure produces an independent alert.
- Authorized external recipients confirm receipt, correct Reply-To and an actual human reply; inspect spam/quarantine and authentication headers.

Distinguish saved, provider-accepted, recipient-server-delivered and operator-replied. [Delivered events](https://resend.com/docs/webhooks/event-types) do not establish inbox placement, reading or completed business follow-up. Do not mark missing recovery capabilities PASS.

# For the Team

A running log of what has changed in this codebase and what is still
outstanding, so anyone picking the project up can get current without reading
the whole diff.

**Read `README.md` for the spec and `CLAUDE.md` for the architectural rules.**
This file is the *status* layer on top of those two — it does not restate them.

- **Last updated:** 29 December 2026 (storefront pages no longer hang when the API fails; the live API's data endpoints return 500 and need someone on the box; storefront build no longer prints CSS warnings; earlier, on 4 November, admin sign-in pages redesigned: a black panel with the white logo beside the form, like the IRIS operations portal; earlier, on 2 November, PHP 8.5 on the box, in CI and in Composer's platform pin; database transactions fixed behind Neon's pooler (no named prepared statements); earlier the same day, order emails link to order tracking; team invitations last 3 days; the email logo no longer shows as an attachment; earlier the same day, emails redesigned in the storefront's look, with the main logo and a footer of the brand's channels, and their copy rewritten without em dashes; earlier the same day, email goes through Resend: package, settings, DNS steps and a `mail:test` command; earlier, on 1 November, post editor: author chosen from the team or typed, and a cover uploaded straight from the editor; earlier, on 31 October, Settings: a live preview of the announcement bar, and the hero's second line editable; earlier the same day, security updates: Laravel 12.70.2, league/commonmark 2.10.7, Symfony 7.4.22, `composer audit` clean; earlier the same day, paid events: a price per person, payment on Paystack when booking, a PDF ticket with a QR code in the confirmation email, check-in at the door, an optional waitlist; seats now counted in people; earlier the same day, storefront: booking forms ask for first and last name and a phone with a country code, themed sessions and new events show on the booking page, a buyer can choose a word for a gift card code and the giver's message shows at checkout; earlier the same day, admin feedback on bookings: new events and themed sessions, a side view for every booking with the DIY photo, workshop bookings grouped by event; earlier the same day, admin feedback on orders: a click anywhere on an order opens it, the side view shows refunds as soon as they're sent, an unshipped order's suggested refund includes delivery, gift card codes can carry a chosen word, and the giver's message shows when a card is checked or applied; earlier the same day, admin feedback on products and customers: the Customers screen loads again, Inventory no longer drops restocked rows, stock is set per colour on the product page, Type follows the category, the colour picker knows colour names, Products has tabs by state; earlier the same day, new team members are invited by email and choose their own password; earlier the same day, admin audit, phase 2: product sizes and colours, Add product, categories, notification switches, FX refresh, audit log and activity feed, own-account editing and admin password reset, refunds through Paystack, orders and customers exports; earlier the same day, admin audit, phase 1: about 30 admin buttons that did nothing now save, among them workshop sessions, general settings and the announcement bar, product details and price, order status, the blog editor, media upload, bookings, waitlist, returns and team; earlier on 28 October, announcement bar shows the saved hours with "to" instead of dashes; gift cards on the storefront: buy one, apply a code at checkout; earlier the same day, gift cards and store credit in the API and admin, off until switched on in Settings › Gift cards; earlier the same day, API rate limit is per storefront visitor, not per Vercel address, when the storefront sends `STOREFRONT_API_KEY`; earlier on 23 October, About page ranges read "to" instead of a dash; earlier the same day, About page slogan ticker off by default; earlier the same day, About page fully editable in Content › Pages › About; earlier the same day, fallback delivery rate is ₵35, set in admin; earlier the same day, checkout keeps the recipient's first and last name; earlier the same day, `GET /products/facets`: the shop's filter types and colours from the catalogue; earlier the same day, header mega menus are built from the catalogue, with image tiles chosen in Content › Menus; earlier the same day, customers have a first and a last name in the database and API; earlier the same day, sign-up phone number is a country code plus the number, saved as E.164; earlier on 22 October, sitemap lists every product and blog post; earlier the same day, booking page: sessions name their workshop, DIY photos upload for real; earlier the same day, product pages keep stock live while open; earlier the same day, customer accounts are live on the storefront: sign in, register, sign out, password reset, order history, guest order lookup; earlier the same day, storefront status badge reads words instead of codes ("Being Checked" for a stock conflict); earlier the same day, order confirmation no longer flickers while it polls, and confirms a Paystack payment by asking Paystack instead of waiting only for the webhook; earlier the same day, WhatsApp checks: local walkthrough of every inbox call, a real Paystack test order and resend, the order builder now uses a location the customer shared as the delivery pin, a rehearsal guide for Meta's test number with opt-in raw-payload logging; earlier on 19 October, WhatsApp phase 4: greeting and after-hours auto-replies, off by default; order and booking updates on WhatsApp for customers who have written in; quick replies with live slots. Phases 0–4 of the WhatsApp plan are built; phase 3 earlier the same day: Order on WhatsApp, from a storefront cart code or built in the inbox, paid by Paystack link, stock held for an admin-set number of hours; phase 2 earlier the same day: a context panel beside each chat for the customer's orders and bookings, live stock, upcoming workshops and the published policies, each insertable into the reply; phase 1 earlier the same day: the inbox is live on the Cloud API, with a webhook receiver, coexistence echoes and history, drafts, templates and the 24-hour window enforced; phase 0 earlier the same day: stock holds are per order, every stock change is logged, orders know their channel; earlier on 18 October: catalogue photos: background removal and an import to R2, `scripts/catalogue/` + `catalogue:import-media`; Opanyin gains Grey, Ohene moves to Ahenema; tests no longer reach Paystack; R2's public domain is `images.goldcoasttokota.store`; earlier on 15 October: the API is dockerized for the Contabo box shared with IRIS, behind IRIS's Caddy on a shared `edge` network; Laravel trusts its own nginx as a proxy; earlier on 11 October: local `db:seed` fixed; zone-based shipping, phase 3: DHL Express for international orders, product customs data, labels and pickup; phase 2: Yango booked on "Mark packed", confirmed by a poller, production-only acceptance; phase 1: Accra / Ghana / International zones, regional rates, delivery priced before payment, a shipment opened on every paid order, manual dispatch from admin; earlier on 10 October: Stories, Bookings, cart drawer, checkout, account, sign-in/register and the header dropdown restyled to match the home page; tests run on GitHub against Postgres 18 for every PR; Neon is live on Postgres 18, migrated and seeded; em dashes removed from the storefront and admin, customer copy reworded; backend installs on PHP 8.3 again; late payments no longer oversell; checkout no longer holds stock locked while Paystack answers; a webhook that fails midway is retried; hosting moves off Render: Vercel + Contabo + Neon + Cloudflare R2; Redis for queue/cache/sessions; seeder needs a real admin password in production; S3 image storage removed earlier the same day)
- **Last commit on `main`:** `a068587` — *Merge pull request #29 from eddie-kay0462/dev*. `feat/backend`, `dev` and `main` were level at `9e35b64` on 10 Oct before this change
- **Working tree:** clean. Everything through the 8–9 Oct storefront fixes (product page, size guide, currency switch, homepage featured row, Vue bump) is committed on `feat/backend` and pushed. The 2 Oct S3 change (`e343bb7`) was undone on 10 Oct — see that entry. The 30 Sep catalogue change is committed (`0fbe207`). The 28 Aug – 8 Sep backend work is committed on
  `feat/backend` (`029b4b7`) and pushed, and `feat/backend` now contains
  everything on `main`. Merging `feat/backend` into `main` is a separate
  decision.

---

## Where the project stands

| Area | Status |
|---|---|
| Storefront — Home | **Built** from Figma |
| Storefront — Shop listing + Product detail + Cart drawer | **Built** from Figma; restyled 27 Aug to the approved Template B mockup — sizes on cards, thumbnail-rail gallery, WhatsApp order handoff |
| Storefront — News & Events (listing + article) | **Built** from Figma *(uncommitted)* |
| Storefront — About | **Built** from Figma *(uncommitted)* |
| Storefront — Sustainability | **Built** from Figma *(uncommitted)* |
| Storefront — About (now incl. Sustainability) | **Built** from Figma; the two routes merged 27 Aug, `/sustainability` 301s to `/about#sustainability` |
| Storefront — Account, Legal, Help, Company, Commerce | **Built** 26 Aug — 17 new page files covering 22 routes. **Auth is no longer inert on the API side:** register/login/logout/me and order history all exist on the `web` guard, so `AUTH_ENABLED` in `composables/useAuth.ts` can be flipped. `POST /feedback` exists too |
| Storefront — Checkout | **Works end to end (1 Oct).** `PaymentStep` posts the cart to `POST /checkout/session` and redirects to the gateway; the order confirmation page waits for payment and empties the cart once the order is paid. Locally the fake gateway completes the payment; **real payments need `PAYSTACK_SECRET_KEY`, and production refuses checkout with a 503 until it is set** |
| Storefront — Order confirmation | **Built, and no longer waiting.** `GET /orders/{reference}` exists and satisfies `ApiOrder` in full. Note the key: **reference, not numeric id** — `/orders/1` is a 404 by design |
| Storefront — Booking | **Built** 27 Aug — real session list from `GET /workshop-sessions`, capacity chips, waitlist, both forms matched to `StoreBookingRequest`. Was scaffold stubs |
| Backend API | **Further along than this file used to claim.** `routes/api.php` serves products, categories, collections, fx-rate, workshop-sessions, bookings, blog-posts, newsletter, pages and site-settings, plus a working `AdminAuthController` (`POST /v1/admin/login`, `/logout`, `GET /me`). No customer auth, no checkout, no orders endpoint |
| Product API contract | **Closed 27 Aug.** `ProductResource` now emits every field `ApiProduct` declares except `rating`/`reviews`. Documented in `docs/api-contract.md` — update it in the same commit as any response-shape change |
| Database | Migrations for admin_users, customers, pages, site_settings, categories, products, inventory_items, fx_rates, collections, workshop_sessions, bookings, blog_posts, newsletter_subscribers, orders, order_items |
| Admin dashboard | **Built, and signed in for real as of 1 Oct** — 36 routes, dark/light/system theming, four-tier roles. Sanctum login, session restore and sign-out work, so **every screen except the dashboard's activity feed now reads live data**. 25 of its 30 API paths exist; the 5 that remain (inbox ×3, activity, audit) are business-owner questions — see open decision 28 |
| Tests | **406 passing** (2 Oct). Feature test files — admin auth, admin products, admin operations/CMS/platform, blog, bookings, FX rate + service, inventory reservation (incl. the concurrent-hold cases), newsletter, products, and as of 28 Aug the Paystack webhook (signature, replay, partial payment), the returns policy and the workshop programme |

Against the README's "Implementation Order": **Phase 3a is done** (Feature 1
core pages, now including every route the chrome links to), Feature 6 (WhatsApp)
is in place, and Feature 2's catalogue endpoints exist. What is still missing on
the backend is the transactional half — checkout sessions and payments
(Feature 4), delivery quotes (Feature 5), notifications (Feature 8) and customer
auth — which is why several storefront pages are complete but deliberately
inert at their last step.

---

## Recent changes

### 29 December 2026 (latest): pages hung when the API failed (storefront); live API is returning 500

**Every server-rendered page hung with no response** whenever the API returned an error. `useApiFetch`'s internal request to `/_api-cache` sent no `Accept: application/json`, so Nuxt answered the failure by rendering its HTML error page, whose `fx-rate` plugin fetched through `/_api-cache` again, without end. The header is now sent. Checked with a production build against the failing live API: Home, About and Legal load; Shop and Stories show the error page with a 503.

**Blocked, needs someone with access to the box:** on 29 December `api.goldcoasttokota.store` answers `/up` with 200, but `products`, `categories`, `fx-rate`, `pages/about` and `site-settings` all return 500. Cause not known yet; start with `docker compose -f docker-compose.prod.yml logs --tail=200 app`.

### 29 December 2026: storefront build's CSS warnings fixed (storefront)

Vercel's storefront build log was full of `Lexical error on line 1: Unrecognized text`, each followed by the whole of `main.css`. They were warnings; the build still succeeded. Tailwind reads comments as well as code, and an example width class containing an ellipsis, in a comment in `composables/useScrollRail.ts`, became invalid CSS. The comment now says it in words. No behaviour change; a build with the Vercel preset is clean. Avoid abbreviated Tailwind classes in comments.

### 4 November 2026: admin sign-in pages redesigned (admin)

Sign in, Forgot password and Choose / Set a new password now share one frame, `components/auth/AuthShell.vue`, laid out like the IRIS operations portal's sign-in. From `lg` up, a rounded black panel sits on the left, with an "Admin" label at the top, the white logo large in the middle and the brand line at the bottom; the form is centred on the right. Fields have a soft fill and a focus ring, and the submit button is a black pill. All of this is scoped to the frame, so the rest of the dashboard keeps its look. On a phone, the panel is hidden and the logo sits above the form. Light and dark modes both work. Sign-in behaviour is unchanged: redirect after sign-in, Keep me signed in, Forgot password, the error notices.

### 2 November 2026: PHP 8.5; transactions behind Neon's pooler (API, deploy)

**Transactions failed on production.** `mail:test` on the box stopped at its first insert with `SQLSTATE[25P02] current transaction is aborted`. The app reaches Neon through its pooler (PgBouncer, transaction mode). PHP 8.3's Postgres driver names each prepared statement and cleans it up later with an SQL `DEALLOCATE`, which the pooler can't track; it fails without raising anything and aborts the open transaction, so the next statement fails. **This affects every multi-step transaction on production**, not just `mail:test`: checkout holds, payments landing, refunds, bookings. Tests never saw it: CI and local Postgres connect directly, with no pooler.
- Fix: `Pdo\Pgsql::ATTR_DISABLE_PREPARES` on both Postgres connections (`config/database.php`, `DB_DISABLE_PREPARES`, on by default). Each query goes to the server with its values as one unnamed statement, so there's nothing to clean up. Emulated prepares were tried first and rejected: they send booleans as 1 and 0, which Postgres refuses for boolean columns.
- **Proved against a real PgBouncer** (1.26, transaction mode, prepared-statement tracking on, as Neon runs it) in Docker: with the PHP 8.3 production image, `mail:test` fails with the same 25P02 without the setting and sends all nine with it. PHP 8.5 with libpq 17+ closes statements in a way the pooler tracks, so the upgrade below avoids it too; the setting stays as the guarantee.
- The full suite passes on real Postgres with it on.

**PHP 8.5.** The box ran 8.3; 8.5 is the current stable release, and what development already runs. `backend/Dockerfile` (`php:8.5-fpm-alpine`), CI's `php-version`, `composer.json`'s platform pin and the docs now say 8.5. No package versions change, every package accepts 8.5, `composer audit` is clean, and the production image builds with all its extensions. **Teammates on PHP 8.3 locally should move to 8.5**: Composer now resolves future updates for 8.5.

### 2 November 2026: order tracking from an email's link (storefront)

Order emails now say "track your order with your order number and this email", linking to `/account?order=GCT-…#track-order` (from `STOREFRONT_URL` on the API).
- The **Track an order** form is its own component, `components/account/OrderLookup.vue`, at the `#track-order` anchor. It fills in the order number from the link; the customer types the email, which is never in the link. The check is unchanged: the email must match the order's.
- Signed out, it sits on `/account` as before. **Signed in**, it also shows there when the link names an order, since a guest order isn't in a signed-in customer's list.
- Checked locally: the link fills the number, a wrong email is refused, the right one opens the order's status page.

### 1 November 2026: Stories fit the site; a missing story has its own page (storefront)

From the client's content feedback, and the launch audit's "Pages that don't fit the website's look", which names Stories: every card and cover was the logo on grey, because the stories have no photos.
- **No photo, no logo.** `components/blog/BlogCover.vue` shows the cover photo when a story has one. Otherwise it shows a quiet tile in the site's own type: the category in tracked capitals, the title, the small brand mark, on the light surface used behind product photos. It's used by the Stories cards and the feature card. A story page without a photo goes straight from its header to the text, rather than showing a stand-in picture.
- **Byline.** The story page shows "By …" from the post's author (set in admin).
- **Body text.** Lists, pulled quotes and images in a story's text are styled to match its paragraphs.
- **A deleted or unpublished story** shows "This story isn't available any more", with All stories, Shop sandals and the three latest stories, instead of the general not-found page (`error.vue`).
- Real stories with photos are still the client's to publish; the post editor can now upload a cover directly.

### 2 November 2026: order tracking in emails; 3-day invitations; logo not an attachment (API, admin)

- **Track your order.** The order confirmation (with a **Track your order** button) and the shipping email tell the customer they can track it with their order number and email, and link to the storefront's order tracking: `STOREFRONT_URL/account?order=GCT-…#track-order`. `STOREFRONT_URL` (`app.storefront_url`) is `http://localhost:3000` locally and `https://goldcoasttokota.store` in production. The email address is left out of the link so it stays out of logs and analytics; the storefront fills in the number and asks for the email (on `feat/storefront-pages`).
- **Team invitations last 3 days** (`auth.passwords.admin_invites.expire`, was 7). The invitation email, `mail:test`, the admin's Add member message and the API contract say so; a test covers a link refused after 3 days.
- **The logo isn't an attachment any more.** Embedded (`cid:`), Gmail listed it as a file called "logo". It's now loaded from a public address, `mail.logo_url` (`MAIL_LOGO_URL`), which defaults to the admin site's copy, `https://admin.goldcoasttokota.store/brand/logo.png`, live today, so it shows in emails sent from a laptop too. Switch it to the storefront's `/brand/logo.png` once that domain is live (same file).

### 2 November 2026: emails in the brand's look (API)

Asked for by Kirk: the emails should look like the website, carry the main logo, lose the em dashes and stock phrasing, and end with the brand's channels.
- **Theme** `tokota` (`config/mail.php` › `markdown`, `resources/views/vendor/mail`): the storefront's black **HANDCRAFTED IN GHANA** band, the main logo on white, Helvetica Neue in black and graphite, hairline rules, panels on the site's light surface, and square outlined buttons in tracked capitals. Only the header, footer and frame are overridden; the rest fall back to Laravel's components.
- **The logo travels inside the email** (`resources/mail/logo.png`, embedded by `TransactionalMail` and shown as `cid:logo`), so it shows in Gmail and on phones without loading anything from a server, including from a local machine.
- **Footer:** INSTAGRAM · WHATSAPP · SHOP ONLINE, then the address and email, all read from Site settings when the email is sent, so admin changes reach every email. A channel with no value is left out. YouTube isn't listed: no channel URL is stored anywhere, so none was guessed.
- **Copy** of all ten templates and every subject and SMS text rewritten: plain and warm, no em dashes, no "Good news" or "we will sort it out", no "Thanks," sign-off (the footer carries the brand). Policy figures are unchanged (48-hour processing, the returns window, delivery estimates). The order email names the country in full. A gift card's code is set large and spaced.
- `SendTestEmailsTest` holds it: every email has the logo, band and footer links, and no subject or body has an em dash. All nine were sent through Resend to a real inbox to check.

### 2 November 2026: email through Resend (API, deploy)

Until now production had no mail provider: `MAIL_MAILER` was blank, so mail fell back to `log` and **nothing was sent**. No receipts, shipping updates, gift cards, booking confirmations or tickets, waitlist pay links, team invitations, password resets or ops alerts. Kirk chose **Resend**.
- `resend/resend-php` added; Laravel's `resend` mailer and `RESEND_API_KEY` were already configured. `composer audit` is still clean.
- **`php artisan mail:test you@example.com`** sends one of each of the nine emails through the configured mailer, directly (not queued), and lists each as sent or failed with the provider's error. `--only=booking_confirmed,admin_invite` narrows it. The order, gift card and booking it describes are created inside a transaction and rolled back, so the ticket PDF is real and nothing is kept. It needs no test factories, so it runs on the box.
- `docs/deploy/contabo.md` section 6, **Email (Resend)**: add the domain (Ireland), the SPF, DKIM and DMARC records in Cloudflare (grey), a sending-only API key, then `mail:test`. The `.env` block now has `MAIL_MAILER=resend` and `RESEND_API_KEY`. The checklist has both.
- **Still to confirm:** whether `hello@goldcoasttokota.store` receives mail (several emails say "reply to this email"), and who `OPS_ALERT_EMAIL` should be.

### 1 November 2026: post editor: author from the team, cover upload (admin)

From the client's content feedback:
- **Author** is a dropdown of the team (`GET /admin/team`), with **Samuel Kumi-Gyau** first and the default for a new post, and **Someone else…**, which opens a box to type any name (a guest writer, or someone without a dashboard account). An existing post whose author isn't on the team opens on "Someone else" with the name filled in. It used to be free text with three suggestions.
- **Upload image** under Cover image uploads a JPG, PNG, WebP or AVIF straight from the editor (`POST /admin/media`, so it's in the media library too) and makes it the cover; **Choose from library** is still there.
- The storefront side (a designed cover for photo-less stories, the byline, a story 404) is on `feat/storefront-pages`.

### 31 October 2026: announcement bar preview; the hero's second line (API, admin)

From the client's settings feedback:
- **Announcement bar preview.** Settings › General › Announcement bar shows the bar as the storefront draws it, above the list. It's live: lines appear as they're typed, before saving. The desktop bar shows the hours, one line at a time, then WhatsApp, flag and currency. A phone-width bar below shows the scrolling marquee. Dots step through the lines, and a pause button stops it. With no lines, it shows the storefront's built-in ones, as the bar would. `admin/components/settings/AnnouncementPreview.vue` copies the bar's look and fallback from `frontend/components/layout/AnnouncementBar.vue`, so change both or neither.
- **Hero second line.** New `site_settings.hero_subheadline`, edited under Home hero › **Second line**. Blank keeps the built-in line ("Get your pair of authentic locally-made Ghanaian footwear."). The storefront side is on `feat/storefront-pages`. **Run the migration** (`2026_10_31_090700_add_hero_subheadline_to_site_settings`).

### 31 October 2026: the hero's second line from Settings (storefront)

The line under the home hero's headline reads `hero_subheadline` (Settings › General › Home hero › Second line in admin). With none set, it keeps the built-in line and its designed line break. Needs the API from `feat/backend` (31 October, `dea851e`); against an older API the built-in line shows, as before.

### 31 October 2026: paid events on the booking page (storefront)

- **Session list:** a paid session shows its price per person in the visitor's currency. A full session reads **Sold out** and can't be chosen unless its event keeps a waitlist (**Full · waitlist**).
- **Booking a paid session:** the form shows people × price and a **Pay GH₵…** button, sends `currency`, and goes to Paystack. A 409 (sold out, or fewer places than the party) says so and reloads the list. Free sessions and the waitlist are as before.
- **Confirmation page** for a `booking` order: "You're booked! Your ticket is on its way", the event, date, people, and **Download your ticket** once the payment has confirmed it; no delivery section, and the cart is left alone.
- Needs the API from `feat/backend` (31 October, `b015ff0`). Against an older API, paid sessions still show and can be booked, but no price shows on the list and the old confirmation page appears.

### 31 October 2026: security updates (API)

`composer audit` reported seven advisories in four packages that were already installed:
- `laravel/framework`: a TokenGuard authentication bypass through non-string API credentials, unauthorized data destruction through relationship inclusion, and XSS on the debug page;
- `league/commonmark`: a raw-HTML filter bypass and a table-parsing denial of service;
- `symfony/http-foundation`: a ReDoS through `Cache-Control`;
- `symfony/mime`: email header injection.

Updated only those four and what they require (`composer update … --with-dependencies`). Every change is a patch or minor release within the existing constraints: **Laravel 12.64.0 → 12.70.2**, commonmark 2.10.0 → 2.10.7, Symfony components to 7.4.22, plus Guzzle, Carbon, Monolog and polyfills. `composer audit` is now clean, and the full suite passes (738). No code changes; deploying is the usual `composer install` from the lock file.

### 31 October 2026: paid events with tickets (API, admin)

Asked for by Kirk: events can charge, customers pay when they book, and the confirmation email carries their ticket.

- **Price.** Workshops › Edit event › **Price per person (GHS)**; blank is free. A session can charge differently (**Price for this date**). `workshop_types.price_ghs`, `workshop_sessions.price_ghs`.
- **Paying.** Booking a paid session holds the seats for 15 minutes and opens Paystack, through an Order of kind `booking` (one line, the tickets; no delivery, no stock), the same path gift card purchases take (`BookingCheckout`). The webhook, verify-on-poll, refunds and the confirmation page work unchanged. Unpaid holds lapse in `ReleaseExpiredReservations` (booking `expired`, seats back); the order stays pending, so a payment that still lands confirms it, flagged **Paid, no seat** (`needs_attention`) if the session filled meanwhile. A booking staff cancelled stays cancelled and raises the refund alert.
- **Ticket.** On payment (`ConfirmBookingForPaidOrder`) the booking is confirmed and emailed with `ticket-WS-n.pdf`: event, date, time, place, people, reference, and a QR code that opens the admin's **Check-in** page for that ticket. The same PDF is at a signed `GET /bookings/{id}/ticket`, linked from the email and the confirmation page. A free event's booking gets a ticket too when staff confirm it. Rendered only when the email is actually sent (`TicketPdf`, dompdf, about 20 KB); the QR code is drawn as a table, since the production image has no GD.
- **Check-in.** Bookings › **Check-in** (`bookings.update_status`): scan the QR code with a phone camera, or type the code. Once per ticket, confirmed bookings only. The booking side view shows payment, the ticket, check-in, **Resend ticket** and **Refund** (through the order).
- **Waitlist.** Each event has **Allow a waitlist when a session is full**, **off by default for new events**, as asked; the six existing events were migrated **on**, so nothing changed for them. Off: a full session is sold out (409). On, at a paid event: joining is free, and promoting **offers** the seat: a pay link by email, a day to pay (`OFFER_HOURS`), seats held meanwhile.
- **Seats are counted in people now.** `occupied_seats` used to count bookings, so a booking for four took one seat and a session could fill past capacity. A party bigger than what's left is refused with how many places remain (or waitlisted).
- **Refunds: staff decide.** `GOLD_COAST_TOKOTA.md` has no cancellation rule for events, so nothing refunds on its own; **waiting on the client** (below).
- New Composer packages: `barryvdh/laravel-dompdf`, `chillerlan/php-qrcode`. `phpunit.xml` raises the test memory limit to 512 MB: the suite renders tickets.
- **Run the migration** (`2026_10_31_090600_add_paid_events`).
### 31 October 2026: booking forms match checkout; themed sessions and new events (storefront)

- **Workshop and DIY forms** ask for first name and last name, and the phone as country code plus number (`FormsPhoneField`, as at checkout). The number is checked before sending and sent as E.164 (`+233241234567`), with `details.first_name` / `details.last_name`.
- **Session list:** a session with its own title ("Halloween Sip & Paint") shows that name, the workshop it belongs to beneath it, and its description.
- **By appointment** now comes from `GET /workshop-types` (those marked by appointment), so one the client adds in the admin appears there; the three from the brand guidelines remain the fallback if the API can't be reached.
- The forms also send the whole `name`, so they work against an API from before this change. Session titles and the by-appointment list need the API from `feat/backend` (31 October, `c00fae8`); without it, sessions show the workshop's name as before.

### 31 October 2026: chosen gift card codes and the giver's message (storefront)

- **Buy a gift card** has an optional "A word for the code" field (2 to 10 letters or numbers). The card then reads `GCT-MAMA-7KQ4`: the four random characters stay, because a code is spent by whoever types it. Sent as `code_word`.
- **The giver's message** shows under the gift card once it's applied in the checkout order summary, and under the balance on Check a balance, from the `sender_name` and `message` that `POST /gift-cards/balance` now returns.
- Needs the API from `feat/backend` (31 October, `8737254`). Against an older API, the field is refused with a validation error and no message shows; nothing else changes.

### 31 October 2026: admin feedback on bookings (API, admin)

- **New events.** Workshops › **New event** adds an experience to the booking page (name, description, when it runs, usual time, length, usual seats, by appointment or not); the pencil on each card edits one, including the six from §15. That's the client's instruction §22.3 asks for before the programme changes. One that has had sessions can't be deleted, only switched off, so its bookings keep their history. `POST/PUT/DELETE /admin/workshop-types`, `workshops.manage` (Staff and up).
- **Themed runs.** A session can have its own **Theme or title** and description ("Halloween Sip & Paint"). It goes by that name on the booking page, the calendar, the waitlist and in Bookings, and stays under its workshop. New `workshop_sessions.title` and `description`: **run the migration**.
- **Side view for bookings.** Clicking any booking, workshop or DIY, opens it on the right: customer with WhatsApp and email buttons, the event and date, or for DIY the reference photo at full width, size, foot length and fulfilment, anything else the form sent, and Confirm / Mark done / Cancel. (`components/bookings/BookingDrawer.vue`.)
- **Grouped by event.** The Workshops tab of Bookings is one collapsible section per event (a themed session's title, or the workshop's name): bookings by date, people booked, how many are waiting, the next date.
- Bookings take `details.first_name` and `details.last_name`; `name` is made from them, so emails, the inbox and the activity feed are unchanged. The storefront form asks for both, and for the phone with a country code, on `feat/storefront-pages`.

### 31 October 2026: admin feedback on orders and gift cards (API, admin)

- **Orders list:** a click anywhere on a row opens the side view (`UiDataTable` takes a `rowClick`; links and buttons in the row keep their own job). The board's cards already did.
- **Refunds showed no change.** The side view kept showing the order as it was when opened, and never listed refunds. It now has a Refunds section (sent through Paystack, put back on a gift card, left to refund, when), updated the moment a refund is sent, and a "Partly refunded" badge in the side view and the list.
- **Refund suggestion before shipping.** §9 keeps delivery charges unless the mistake was ours, so the suggested amount left delivery out. An order that hasn't been sent out has had no delivery, so its suggestion now includes it. Once it's shipped, delivery is left out as before. The amount stays editable either way.
- **Chosen gift card codes.** The buyer (storefront, `code_word` on purchase) or an admin (Issue store credit) can give a word, and the card reads `GCT-MAMA-7KQ4`. The four random characters stay, because a code is spent by whoever types it and a bare word can be guessed. Codes now match ignoring dashes, so a typed `gct mama 7kq4` works.
- **The giver's message:** `POST /gift-cards/balance` sends `sender_name` and `message`, which the storefront shows on the balance check and when the card is applied at checkout (on `feat/storefront-pages`).
- Gift cards were already redeemable at checkout on `main` and `dev` ("Gift card or discount code" in the order summary); `feat/backend` had not merged `dev` since then, so a storefront run from it showed the old placeholder. `dev` is now merged in.

### 31 October 2026: admin feedback on products, inventory and customers (API, admin)

The client's notes from testing, each fixed at its cause:

- **Customers showed nothing** (`undefined is not an object (evaluating 'value.currency')`). The screen read lifetime value, last order and country, and the API sent none of them. `GET /admin/customers` now sends `lifetime_value` (cedis, orders paid onward), `lifetime_value_usd` (dollar orders, kept separate rather than converted), `last_order_at`, `country` (from the latest order's address) and `order_count`. The detail page asks for that customer's orders (`?customer_id=` on admin orders) instead of filtering one page of everyone's. `formatMoney` shows "-" for a missing amount instead of throwing.
- **Restocked variants vanished from Inventory.** There are 681 stock rows; the screen asked for one page of 500, scarcest first, so a row that gained stock fell off the end. Whole-set screens (Inventory, Products, Customers, Orders, the board, Analytics, a customer's orders) now load every page. Inventory also sorts by product, colour and size, so a row stays where it was after an adjustment, and is highlighted for a few seconds.
- **Stock on the product page.** The Stock section is one collapsible row per colour, with that colour's sizes inside and each count editable and saved in place (the same call as Adjust). The clock icon opens Adjust for history and the low-stock threshold.
- **Type follows the category.** `GET /admin/categories` sends each category's usual `product_type`, taken from its products. Choosing a category fills Type in, unless someone has typed their own.
- **Colour picker knows names** (`admin/utils/colours.ts`): typing "Tan" sets the catalogue's tan swatch, picking a swatch for an unnamed colour names it after the nearest one, and the catalogue's ten colours are one-click chips.
- **Products tabs:** All, On sale, Drafts, Out of stock, Low stock, Pre-order. A draft is a product that isn't on sale: no new status was added. On Drafts, the bulk action is "Put on sale".

`Order::REVENUE_STATUSES` is now the one list of statuses that count as money taken (dashboard, order `?paid=1`, customer spend).

### 31 October 2026: new team members choose their own password (API, admin)

Asked for by Kirk: adding someone in Team no longer means typing a password for
them. **Send invitation** creates the account and emails them a link to choose
their own; nobody else ever sees it. Until they do, the account has a random
password and can't sign in, and the team page shows **Invited · no password
yet**.

- `App\Services\Team\AdminInvites`, a new `admin_invites` password broker
  (same token table, a week long instead of an hour), and the
  `mail/admin-invite` email. The link opens the admin's `/reset-password` with
  `invite=1`, which reads "Choose your password".
- `password` is now **prohibited** on `POST`/`PUT /admin/team`. Edit member has
  **Send the invitation again** for someone still invited, or **Send a password
  link** (the ordinary one-hour reset email) for someone already set up.
- New `admin_users.invited_at`, cleared once they choose a password. **Run the
  migration on the box.**

Tests: 716 passing.

### 31 October 2026: admin audit, phase 2: the parts that needed API work (admin, API)

**Run on the box after deploy:** `php artisan migrate --force --database=pgsql_direct`
(four migrations: `notification_channels` on site settings, `admin_audit_entries`,
`admin_password_reset_tokens`, and refund columns on orders). `ADMIN_URL` must be
set on the box (it is in `docs/deploy/contabo.md`): admin reset emails link to it.

- **Product sizes and colours.** New `PUT /admin/products/{id}/variants`
  (`App\Services\Catalogue\ProductVariants`): one stock row per colour and size,
  new ones at 0. Removing a size or colour that still has stock asks first
  (`remove_stocked`); one with units held for a checkout is refused. A product's
  page has a **Sizes & colours** editor (`components/products/VariantsEditor.vue`,
  which also takes a run like "36 to 45"), plus a Type field for the shop filter.
- **Add product** is back, at `/products/new`: name, slug, SKU, category, type,
  price, description, sizes and colours, saved **off sale** so it can't appear in
  the shop before it has photos and stock. The product page opens next.
- **Categories:** add, rename, delete (empty ones only). `GET /admin/categories`
  answers `{categories, collections}`, but every admin screen read it as a list,
  so the Categories page and the category dropdowns showed nothing live. Now
  read through `composables/useCategories.ts`.
- **Settings › Notifications:** each of the five customer messages can be
  switched off for email or SMS; stored in `site_settings.notification_channels`,
  and the dispatcher skips a switched-off channel. Password resets and gift
  cards always go.
- **Settings › Store:** "Refresh now" fetches the exchange rate
  (`POST /admin/settings/fx/refresh`, Super Admin).
- **Settings › SEO:** the "Defaults" form controlled nothing: the storefront has
  no global title template or fallback description. It's now a plain statement
  of how pages are titled. Its gap check now looks for posts with no excerpt.
  **API:** `GET /blog-posts` now sends `excerpt` (also as `subtitle`, the
  name the storefront's cards and article deck already read, and what its
  description falls back to), `meta_description` and `cover_image_alt`. Until
  now nothing typed into a post's excerpt reached the storefront.
- **Audit log and activity feed are live**, no longer sample data.
  `RecordAdminAction` (on every signed-in admin route) writes one row per
  successful change: who, their role, what, which record, and the names of the
  fields sent, never their values. The dashboard's Recent activity is read from
  orders, bookings, stock recounts, WhatsApp messages, posts and new customers.
- **Account:** name, job title, email and password save (`PUT /admin/me`; a
  new email or password needs the current one). **Forgot password?** on the
  admin login works: `/forgot-password` and `/reset-password`, with their own
  token table so a customer account under the same email can't collide.
- **Refunds through Paystack**, from the order panel (`POST
  /admin/orders/{reference}/refund`, `App\Services\Payment\OrderRefunds`,
  `components/orders/RefundModal.vue`). Partial refunds are allowed, but never
  more than was paid. The amount starts at what's left less delivery (§9:
  delivery isn't refunded unless the mistake was ours). Any gift card part goes
  back on its card. The order turns `refunded` once nothing is left. A gift card
  purchase is refused, with instructions.
- **Exports:** Orders (`/admin/orders/export`, with `from`/`to`/`paid`),
  Customers (`/admin/customers/export`) and Analytics (the paid orders in its
  date range) download as CSV.
- **Bug found:** the orders list, the fulfilment board and Analytics only ever
  saw the newest 25 orders, because the API pages at 25 and those screens page
  and total in the browser. The orders API takes `per_page` up to 500, plus
  `from`/`to`. Analytics now asks for its own date range. The customers list
  does the same (it stopped at 50).

Tests: 712 passing (31 new across variants, categories, notification switches,
FX refresh, audit, own account and password reset, refunds and exports).

### 31 October 2026: admin buttons that did nothing now work (admin, API)

An audit of the admin app found about 30 controls that looked finished but did
nothing: no click handler, a modal that only closed, or an upload that said
"still to be built". Most had an API endpoint already. Phase 1 wires those up.
Phase 2, the ones that need new API work, is listed under "What is left to do".

**Now working**
- **Workshops:** New session, plus an "Upcoming sessions" list with edit and
  delete (one modal, `components/bookings/SessionModal.vue`, also used by the
  Calendar: click a day to add one, or a session to edit it). DIY turnaround
  times can be edited. "Upcoming" no longer counts from a hard-coded 21 August.
- **Settings › General:** contact email, phone, address, Instagram URL and hero
  headline save. They had no save at all, and the address field read
  `addressLine`, which the API never sent. There's a new **Announcement bar**
  editor: up to five lines, saved to `site_settings.announcements`.
- **Products:** name, slug, category, description, on sale and featured save,
  and so does the price. Before, the fields couldn't even be typed in. Products
  can be deleted (with a confirm), and the list takes selected ones off sale.
  The product page now loads its own sizes; it used to take the 50 scarcest
  sizes in the catalogue, which often left out the product's own.
- **Orders:** the drawer moves an order on (start making it, mark shipped or
  delivered when there's no shipment) and cancels an unpaid one. **API:**
  cancelling a pending order in admin now frees the stock it held, as the
  WhatsApp cancel already did; before, it waited for the hold to lapse.
- **Blog:** save draft, publish, update, unpublish and delete, with the cover
  picked from the media library and an excerpt field. **API:** changing
  `is_published` now needs `content.publish`. Staff could publish before,
  though the screen said they couldn't. Publishing also dates the post now:
  without `published_at` a post never showed on the storefront.
- **Media:** upload works, and alt text can be edited. **API:** new
  `PATCH /admin/media/{id}` for alt text. Delete, with a warning that pages using
  the image will show it broken.
- **Bookings:** confirm, done and cancel. The page was reading fields the API
  didn't send (reference, customer, workshop, attendees), so **API:** each
  booking now carries them, plus its queue position (see `docs/api-contract.md`).
- **Waitlist:** promote (only while a seat is free; the customer is messaged)
  and skip. The page used to say promotion is automatic. It isn't, and the copy
  now says so.
- **Returns:** a modal moves a return through approved, received, then refunded,
  exchanged or rejected. "Refunded" still doesn't send money; the modal says to
  refund in Paystack too.
- **Team:** add, edit and remove members, and Extend access actually extends.
  `team.extend_access` existed only in `admin/utils/permissions.ts`, never in
  `AdminCapability`, so an Admin saw Extend buttons the API refused. It's gone;
  §18 puts users under the Super Admin (`team.manage`).
- **Newsletter:** Export CSV downloads (new `composables/useDownload.ts`).
- Removed until they exist: product Import, product Duplicate, the order
  drawer's Refund.

Also: `admin/utils/apiErrors.ts` (`failureMessage`), the one way these screens
turn an API refusal into a sentence. `UiSelect` takes `disabled`. Workshop
session dates from the admin API are `YYYY-MM-DD`; they were full timestamps, so
no session ever landed on a calendar day.

Tests: 681 passing (5 new: stock freed on cancel, staff can't publish,
publishing dates the post, media alt text, booking fields).
### 28 October 2026: announcement bar hours read "to" (storefront)

The bar showed the saved `business_hours` as typed, "Mon–Sat · 9am–5pm GMT".
It now reads "Mon to Sat · 9am to 5pm GMT", as the About page already did.
`formatHours` (`utils/formatters.ts`) does it for both: en and em dashes
become "to", and a plain hyphen does between two days or two times, so a
hyphenated word is left alone. The stored setting is unchanged (the WhatsApp
inbox reads it too), so it works whatever the client types in admin.

### 28 October 2026: gift cards on the storefront

The storefront half of the entry below. Nothing changes for customers until an
Admin puts gift cards on sale in Settings › Gift cards.

- **`/gift-cards`**: while on sale, choose one of the configured amounts, say
  who it's for (name, email, optional "from" and message), give your own name
  and email, and pay on Paystack. While off, it's the WhatsApp page as before.
  A balance check shows whenever any card exists; the client's terms show
  under the form once written. Amounts show in the visitor's currency; the
  card itself holds cedis.
- **Checkout**: the order summary's inert "Discount code" field is now "Gift
  card or discount code". A gift card or store credit code is checked and comes
  off the total (`composables/useGiftCardCode.ts`); anything else still gets
  the "send it on WhatsApp" message, since discount codes don't exist online.
  The payment step sends the code, shows what's left to pay, and says so when
  the card covers everything (the API then pays the order without Paystack). A
  code refused when the order is placed is removed, with a message.
- **Order confirmation**: shows the gift card line on a sandal order. A gift
  card order reads "Your gift card is on its way", has no delivery section, and
  leaves the sandal cart alone.
- Checked locally end to end: a ₵500 card bought in the browser, paid, issued
  and both emails logged; the code applied at checkout took the total to ₵0.

### 28 October 2026: gift cards and store credit (API and admin)

Decided with Kirk on 28 Oct: bought online through Paystack and emailed to the
recipient, fixed amounts set in admin, expiry an admin setting that starts at
"never", terms written by the client, **off until switched on**. One
balance-code system also covers the store credit §11/§21 offers when an item
becomes unavailable after purchase. The storefront half is on
`feat/storefront-pages`.

- **Model.** `gift_cards` (code `GCT-XXXX-XXXX-XXXX`, GHS balance, `purchase` or
  `store_credit`, recipient, optional expiry) and `gift_card_transactions`, an
  append-only ledger (`issue`, `redeem`, `release`, `reclaim`, `adjust`).
  `GiftCardService` is the only thing that changes a balance, always under a row
  lock. Settings live on `site_settings` (`gift_cards_enabled`,
  `gift_card_amounts`, `gift_card_expiry_months`, `gift_card_terms`).
- **Buying** (`POST /gift-cards/purchase`, `GiftCardCheckout`): an `Order` of
  kind `gift_card` with one line and no delivery, so the Paystack webhook,
  verification and the confirmation page work unchanged. When it's paid,
  `IssueGiftCardForPaidOrder` issues the card in cedis and emails it to the
  recipient; the buyer gets a receipt instead of the sandal confirmation; no
  shipment is opened and no stock is touched. A card can't be bought with
  another card.
- **Spending** (`gift_card_code` on `POST /checkout/session`): the balance comes
  off the cedi total inside the transaction that holds the stock, then converts
  for USD. A card that covers the whole order pays it on the spot (gateway
  `gift_card`, no Paystack). The balance goes back when the payment session
  fails to open, the hold lapses unpaid (`ReleaseExpiredReservations`), or the
  order is cancelled unpaid in admin or the WhatsApp inbox. A payment that lands
  after that takes it again; if the card can no longer cover it the order stays
  paid and a shortfall is logged.
- **Balance check** (`POST /gift-cards/balance`), throttled 10/min. Settings
  (`GET /gift-cards/settings`) also say whether checkout should show a code
  field: yes whenever a card exists, so store credit works before cards go on
  sale.
- **Admin.** Orders › Gift cards (search by code, name, email or order; a card's
  history line by line; resend its email; correct a balance with a reason;
  disable), "Issue store credit", and Settings › Gift cards (on sale, amounts,
  expiry, terms). New capabilities `gift_cards.view` (every tier),
  `gift_cards.resend` (Staff and up) and `gift_cards.issue` (Admin and up, like
  refunds), in `AdminCapability` and `admin/utils/permissions.ts`. The order
  drawer shows the gift card deduction; Analytics labels orders paid by card.
- **Migration:** `2026_10_28_090000_create_gift_cards`. Run it on the box with
  the others. Nothing goes on sale until an Admin turns it on.
- 20 new tests in `GiftCardTest`; 676 pass. `docs/api-contract.md` has the
  endpoints.

### 28 October 2026: launch audit blockers 1 to 6 (storefront)

Works through the [Storefront Launch Audit](https://claude.ai/artifact/YBpAgmG28DViarUNJZ7a5H)'s
blockers, each decided with Kirk on 28 Oct. Blocker 7 (deploy and migrations
on the box) is a human step; gift cards are planned after launch (below).

- **Real products no longer show as "not found" (blocker 1).**
  - `composables/useApiFetch.ts` is now how pages read the API. During a
    server render it sends `X-Storefront-Key` (`NUXT_STOREFRONT_API_KEY`,
    server-only) and the visitor's address, so the API limits each visitor
    rather than Vercel's one address (the API half is the entry below).
  - Public catalogue reads (products, facets, recommendations, stories, pages,
    menus, site settings, the display FX rate; list in `utils/apiCache.ts`) go
    through `server/routes/_api-cache`, a one-minute cache on the storefront
    server. **Pages themselves are not cached**: they render each visitor's
    currency and cart from cookies, which a page cache would serve to everyone.
    Locally, 750 renders across five pages cost the API 11 requests. Stock
    polling, workshop sessions, orders and accounts still go straight to the API.
  - A failed API call is now a "try again" (503) page. Only the API answering
    404 makes a product or story "not found" (`utils/apiError.ts`). The Figma
    demo catalogue and sample stories that used to stand in for real stock are
    deleted (`utils/designCatalogue.ts`, `DESIGN_POSTS`,
    `SUSTAINABILITY_POSTS`), along with the cart drawer's demo suggestions and
    the story page's related row, which had only ever shown sample posts.
    An empty filter result now says so instead of showing demo products.
- **Branded error page (blocker 5).** `error.vue`: site header and footer, a
  plain message, Shop and Help buttons, four products under a 404, and "Try
  again" on any other error. Titled "… | Gold Coast Tokota".
- **Policy pages (blockers 2 to 4).** Shipping, Returns, Privacy and Terms are
  GOLD_COAST_TOKOTA.md §8 to §11, kept to its wording (ranges read "to"; UK
  spelling, as on the rest of the site), marked `approved` in
  `utils/policyContent.ts`, so they show without the draft banner. A page
  the client publishes in Content › Pages still takes priority
  (`usePageContent`). Returns is now 7 days and refunds 7 to 14 business days;
  Privacy names Paystack and Vercel Web Analytics, with no Stripe or Google
  Analytics. Policy sections can now hold bulleted lists. Bulk orders and
  Accessibility keep their banners until the client sends text.
- **Do Not Sell, Supply Chain Transparency and Vendor Code of Conduct are
  removed.** They aren't in the brand reference; their URLs 404 and they're
  out of the sitemap.
- **Vercel Web Analytics** (`@vercel/analytics` 2.0.1, `@vercel/analytics/nuxt`):
  page views, cookieless, no consent banner. **Turn on Analytics in the
  storefront's Vercel project**, or the script 404s on every page.
- **Blocker 6:** `/community/submit` sends photos to WhatsApp or Instagram
  instead of a form that sent nothing; `/gift-cards` says gifts are arranged on
  WhatsApp, with no fake balance check. `/careers` loses its "Diversity, equity
  and inclusion" section, which called itself a placeholder.
- **Deploy:** set `NUXT_STOREFRONT_API_KEY` on the storefront's Vercel
  project, the same value as `STOREFRONT_API_KEY` on the box. Without it the
  site works but every visitor shares one 120-a-minute limit again.
- **Next, after launch: gift cards and store credit**, decided 28 Oct. Bought
  online through Paystack and emailed to the recipient, fixed amounts set in
  admin, expiry an admin setting that starts at "never", terms written by the
  client, off until switched on. One balance-code system also serves the store
  credit §11/§21 promise when an item is unavailable.

### 28 October 2026: storefront visitors get their own rate limit (API)

Launch audit blocker 1. The storefront renders on Vercel, so every server-side
fetch reached the API from one address and the whole site shared one
120-a-minute budget. Past it, product pages answered 404 and the shop fell
back to demo products.

- The `api` limiter (`AppServiceProvider`) now accepts a shared secret,
  `STOREFRONT_API_KEY`, sent as `X-Storefront-Key`. With it, the bucket is the
  visitor address the storefront forwards in `X-Storefront-Client-IP`, at the
  same 120 a minute, under a 3000-a-minute ceiling for the storefront as a
  whole. Without the key (or with a wrong one) the forwarded address is
  ignored, so it can't be used to dodge the limit.
- **Deploy:** set `STOREFRONT_API_KEY` on the box (`openssl rand -hex 32`) and
  the same value as `NUXT_STOREFRONT_API_KEY` on the storefront's Vercel
  project. The storefront half is on `feat/storefront-pages`.
- Pinned in `StorefrontRateLimitTest`. 656 tests pass.

### 23 October 2026: About page ranges read "to" (API)

`AboutPage::defaults()` writes the page's ranges with "to" instead of a dash,
at the client's request: "5 to 25%", "10:00 AM to 1:00 PM", "9:00 AM to
4:00 PM", "Monday to Friday". Saved About content keeps whatever it was saved
with; production has none saved, so it takes these.

### 23 October 2026: About page closing buttons; no dashes in ranges (storefront)

- **Buttons:** "@goldcoasttokota on Instagram" was held to the standard 240px
  width, so it wrapped to two lines and stood 56px against WhatsApp's 44px.
  It now sizes to its label, on one line, at the same 14px type. Both are 44px
  at desktop and on a 375px phone. Under 360px the label is too long for one
  line and still wraps.
- **Dashes:** ranges on the page read "to": "5 to 25%", "10:00 AM to
  1:00 PM", "Monday to Friday" (fallback defaults; the API defaults change on
  `feat/backend`), and the closing band's hours read "Mon to Sat · 9am to
  5pm". The hours setting itself is shared with the announcement bar, so it's
  reworded on the About page only; the bar still shows "Mon–Sat".

### 23 October 2026: About page slogan ticker off (API)

`AboutPage::defaults()` now has `slogans.visible = false`, at the client's
request, so the "Crafted with Purpose · Inspired by Culture · Made in Ghana"
band no longer shows. Its phrases are kept; it can be switched back on in
Content › Pages › About. A page whose About content was already saved keeps
its saved setting. Production has none saved yet, so it takes the new
default. Pinned in `AboutPageTest`.

### 23 October 2026: About page slogan ticker off (storefront)

The scrolling "Crafted with Purpose · Inspired by Culture · Made in Ghana"
band is hidden by default, at the client's request (`visible: false` in the
fallback defaults; the API default changes on `feat/backend`). Its phrases
are kept, so it can be switched back on in Content › Pages › About.

### 23 October 2026: About page fully editable in the admin (API, admin)

- `pages.content` (jsonb, migration `2026_10_23_130000`). `App\Support\AboutPage`
  holds defaults, validation and the merge; null content = all defaults.
- `GET /pages/about` returns `content` with image URLs resolved.
  `GET|PUT /admin/pages/about` (`content.view` / `content.write`).
- Links must be http(s) URLs; post IDs pattern-checked; unknown keys dropped.
- Admin: Content › Pages › About (`pages/pages/about.vue`): one card per section,
  show/hide, list editor (add/remove/reorder), media-library image picker.
- **Fixed the same day: the generic page editor saves.** Its Save button had
  no handler, and the API bound pages by id while the editor asked by slug, so
  Privacy, Terms, Returns and the rest could never be edited. `Page` now
  resolves either an id or a slug, and Save sends title and body (sanitised
  server-side). Test in `AdminCmsTest`.
- **Clicked through in a browser** (admin dev server, local API, as Staff):
  edited the hero heading, hid Recognition, added a team member, saved; the
  API served all three. Local content was reset afterwards.
- 652 backend tests pass (6 new in `AboutPageTest`, 1 in `AdminCmsTest`).
  **Run the migration.**

### 23 October 2026: About page is fully editable (storefront)

Every About section now renders from `GET /pages/about` → `data.content`
(API on `feat/backend`): hero, statement, story, figures, materials, people,
ahenema, experiences, carousel posts, slogans, recognition, mission/vision,
social links. Each section can be hidden. `utils/aboutContent.ts` is now the
type plus fallback defaults (same copy as `AboutPage::defaults()`; change
both). Checked: an admin save showed on the rendered page; a hidden section
is not rendered.

### 23 October 2026: About page redesigned from the brand's own story

The old `/about` was mostly template copy over stock photography: "the best,
ethical factories around the world… the same ones that produce your
favorite designer labels", compliance-audit scores "of 90 or above",
"Radically Transparent" pricing with a cost-breakdown graphic, and photos of
a shirt, a washing drum and a recycling sign on tarmac. None of it was this
brand. It's rebuilt from `GOLD_COAST_TOKOTA.md`, the brand's Instagram and
YouTube, and Ghanaian business press. **Every fact, figure and post lives in
`utils/aboutContent.ts` with its source**, so it's updated in one place.

**The page, top to bottom:**
1. **Hero:** "Crafted with purpose. Inspired by culture." (§24) on deep
   black, beside the Ahotoso ahenema (black leather, gold crowns).
2. **Statement:** still the CMS `about` body. The seeded line is now also the
   fallback.
3. **Our story:**
   - Samuel's sandals gave way on the way to a mentor; in 2022 he decided to
     build the brand, and it was established in 2023 (Business Beat, Feb 2025).
   - Before the first pair he researched how customers abroad saw African
     footwear (Springboard, May 2026).
   - The quote, "We are changing the narrative about manufacturing in Africa",
     is linked to its source.
4. **Figures**, each dated and linked: 2,500+ pairs and 5 tonnes of tyres and
   denim (Business Beat, **Feb 2025**), 5–25% reclaimed material per pair
   (Ghana Climate Innovation Centre), about 20 pairs a day (Springboard, May
   2026).
5. **Materials** (`#sustainability`, which the home banner and the
   `/sustainability` redirect still land on): car tyres via FITA Autotech,
   water sachets, denim, leather and velvet.
6. **People:** the brand's own team photo (1529px), captioned "The Gold Coast
   Tokota team with FITA Autotech, who supply the tyres"; trains and employs
   young people, women and people living with disabilities. Samuel Kumi-Gyau
   (Founder & CEO) and Mary Seade (Operations Lead), per §17.
   - **Changed the same day, at the client's request.** The first pick (an
     artisan at the bench) was 544px and soft at that size.
   - **Video stills didn't work either.** Frames from the brand's YouTube and
     collaboration videos were 360p with burned-in subtitles, or shot outside
     the gate, and Instagram needs a login to download.
   - **So the team photo moved here,** and the hero took the **Ahotoso**
     ahenema, black and gold, from the brand's own catalogue photography
     (copied to `public/design/about-hero-ahotoso.webp`).
7. **The ahenema:** royal heritage and Orthopaedic Ahenema, with the
   Kentehene catalogue photo (copied to `public/design/`).
8. **Experiences:** four of §15's workshops with their times as written there,
   and Book an experience.
9. **From the workshop:** the carousel (below).
10. **Slogan ticker:** now the brand phrase plus "Made in Ghana" (was "Keep it
    Clean / Do right by people / Keep It Local").
11. **Recognition**, each linked to its source:
    - Orange Corners Ghana (Cohort 9);
    - Ghana Climate Innovation Centre (Cohort 10, Dec 2024);
    - BlueInvest Africa Blue Economy Program award (Oct 2025);
    - Africa Business Bureau, third place (Dec 2025);
    - YEF Entrepreneurship Challenge, sixth place (Apr 2026).
12. **Mission & vision** (§1), headed "Where we’re going." (was "We're on a
    mission to clean up a dirty industry").
13. **The latest:** falls back to the newest posts when none are in the
    programme categories, instead of an empty row.
14. **Closing band:** the Instagram button falls back to @goldcoasttokota, and
    is square like the rest of the site.

**The carousel (`AboutSocialCarousel`).** Eleven posts, the brand's own first:
- **YouTube:** Trash to handcrafted ahenema, and Paint your story (both the
  brand's channel); Adom TV's DIY shoemaking; Conrado TV's From trash to
  treasure; Orange Corners/Joy Business; Springboard Hangout; The Next Africa.
  All checked embeddable through YouTube's oEmbed.
- **Instagram** (reels): the **Nubuke** collaboration (the tyre shoe, and the
  4 Oct workshop event; added at the client's request); Edlys Montessori's
  school visit; Africa Day Sip & Paint with MTN Ghana; ahenema with Wode Maya.

How it behaves:
- It swipes, with arrows on larger screens.
- **Nothing third-party loads until a card is tapped.** YouTube cards use the
  video's own thumbnail. Instagram's images expire, so its cards are black
  tiles with the post's subject.
- A tapped card opens a black lightbox at the post's shape: 9:16 for Shorts
  and reels, 16:9 for interviews, Instagram's official embed. YouTube plays
  from youtube-nocookie.com.
- Escape closes it, focus returns to the card, and the page doesn't scroll
  behind it.

**Removed:** the factories, quality and prices blocks, the two wide stock
images, and `AboutProgressGrid` / `AboutExploreGrid` (deleted). Section-nav
tabs are now Our Story, Materials, People, Experiences, Watch, Recognition
and The Latest.

**Checked in headless Chrome at 1440 and 375px:**
- no horizontal scroll;
- the player opens a Short at 428×760 and an interview at 1100×619 on
  desktop, and full width on a phone;
- the Nubuke reel loads Instagram's embed;
- the only console errors were the test port's CORS refusals on `/me`.

**For the client to confirm:**
- **The figures:** the 2,500 pairs, 5 tonnes and fifteen staff are from Feb
  2025, so they're probably out of date.
- **Staff names:** `GOLD_COAST_TOKOTA.md` says Isaaka is Production Lead;
  VC4A lists Clinton Quesi. Only Samuel and Mary are named on the page.
- **Instagram setting:** set **Instagram URL** in admin site settings; the
  footer shows no Instagram link until it's filled.
- **More photography:** the project has no sharp photo of artisans at work.
  A few high-resolution workshop shots from the client would be the best
  People and hero images; swap them in `People.vue` / `HeroSection.vue`.

### 23 October 2026: contact form is the same width as the other forms

The note form on `/contact` (`FormsFeedbackForm`) stretched across its column,
about 650px on a laptop, while sign-in, sign-up and order tracking are 440px.
It's now `max-w-[440px]` with the same 20px between fields, so every form on
the site lines up.
- **Message** is a five-row text box. It was a one-line input, for a note.
- **Name and Email** autofill.
- **The button** reads "Send message" (was "Send Feedback").
- **The thank-you line** is "Thanks, your message is with us." It doesn't
  promise an email reply, because nothing says one is sent.

Checked in headless Chrome: every contact input measures 440px at 1280px,
like sign-up's and order tracking's, and runs full width (335px) on a 375px
phone.

**Not changed:** the form still has no error message if the send fails.

### 23 October 2026: fallback delivery rate is ₵35 and set in admin

**What it is.** The rate checkout charges when no courier can give a live
price, so a courier outage never blocks payment. The Ghana rate is also what a
region with no rate of its own pays (`SHIPPING_UNPRICED_REGIONS=fallback`).
It was ₵25 for Accra and Ghana, and env-only (`SHIPPING_FALLBACK_*`).

**Now:**
- **₵35 for Accra and the rest of Ghana**, at the client's request.
  International stays ₵350.
- **Set in admin:** Settings › Delivery › *Fallback delivery rates*, above
  the regional rates. They're prices, so **`pricing.write`** (Admin and up)
  via `PUT /admin/shipping/fallback-rates`, like the regional rates. Staff
  see them read-only.
- **Stored on `shipping_settings`** (`fallback_accra_ghs`,
  `fallback_ghana_ghs`, `fallback_international_ghs`) and read through
  `ShippingSetting::fallbackRate()` by `ManualCarrier`, the admin delivery
  summary and the inbox context panel. Unset, a zone falls back to
  `config('shipping.fallback_rates')`, whose defaults are now ₵35 / ₵35 / ₵350.
- **The migration writes ₵35 to the row,** so an env var still set to 2500
  (as `.env` had) doesn't keep charging ₵25. `.env.example` is updated. The
  box's `.env` can keep or drop its `SHIPPING_FALLBACK_*` lines; the admin
  value wins either way.

**Checked:** 645 backend tests pass.
- 9 tests that pinned ₵25 now expect ₵35. A USD order's shipping is $2.80 at
  the test's 0.08 rate.
- 4 new in `FallbackRatesTest`: defaults, an admin sets them, Staff can't,
  validation.
- 1 new in `ShippingQuoteTest`: an admin-set Ghana and international rate is
  what the quote charges.

Migrated locally: ₵35 / ₵35, international on config. The admin page builds
but **wasn't clicked through in a browser**.

**To deploy:** run the migration.

### 23 October 2026: checkout keeps the recipient's first and last name (API)

`POST /checkout/session` accepts `shipping_address.first_name` and
`last_name` (each optional, up to 120 characters).
- **With the parts,** `full_name` is built from them (`PersonName::join`).
  Both parts are kept on the order's `shipping_address` next to it.
- **Everything that reads the recipient,** Yango and DHL labels, receipts and
  notifications, admin order screens, still reads `full_name`, unchanged.
- **A lone `full_name`** (the WhatsApp order builder, an older storefront)
  still works.
- **Neither** is refused on `full_name`, as before.

This is done in the request's `prepareForValidation`. The shared
`ResolvesCheckoutItems` one is aliased (`normaliseDestination`) and still runs
first. 640 backend tests pass: 3 new in `CheckoutSessionTest` for parts, a
whole name, and neither. No migration (the address is JSON).

### 23 October 2026: checkout recipient name in two parts; phone with country code (storefront)

**Name.** The checkout's one Full name box is now **First name** and **Last
name** (`shipping given-name` / `shipping family-name` autofill), side by side
from 640px. It's the recipient, who isn't always the buyer.

The address payload (`addressPayload`) sends `first_name`, `last_name` **and**
`full_name` (the two joined):
- couriers, receipts and the admin go on reading `full_name`;
- the API on `feat/backend` stores the parts too;
- an API without that change simply ignores them.

**Phone.** The box is now the sign-up page's `FormsPhoneField`:
- a country-code picker plus the number;
- the code **follows the delivery country** (Ghana +233, UK +44, US +1, …);
- it can still be changed by hand, for a Ghana number on a UK delivery;
- it's validated against that code (9 digits for Ghana);
- it's sent as **E.164** (`+447700900123`).

The old rule ("Include your country code") is gone. Ghana numbers were
already validated, now through the same rules as sign-up.

Checked in headless Chrome against the dev server and local API:
- choosing United Kingdom, then the US, moved the code to +44, then +1;
- the shipping quote went out with `first_name` Jane, `last_name` Doe,
  `full_name` "Jane Doe" and phone `+447700900123` (typed as 07700 900123).

### 23 October 2026: announcement bar redesigned

The black strip above the header was already `#000` with white type, but it
read as grey and busy:
- two lines of light (300) type at 10 and 12px, which anti-aliasing greys
  on black;
- mixed case on a phone and capitals elsewhere;
- a currency pill with rounded corners and a 40%-white border.

It's now **one 40px line** in a single type treatment: the header nav's
tracked capitals (11px, 1.4px tracking) at **weight 400, pure white on pure
black**.
- **Desktop:** support hours on the left, the rotating message centred on the
  bar, and Message us on WhatsApp (from `lg`), the flag and the currency
  switch on the right.
- **Phone:** the messages and the hours scroll in one marquee that fades at
  its edges, beside the flag and currency.
- **Currency switch:** square, with a solid white edge. The active currency is
  filled white, the other is white type with a faint hover. That matches the
  site's square controls.
- The bar's layout (flag and currency included) moved from `Header.vue` into
  `LayoutAnnouncementBar`.

The header is 18px shorter on desktop and 6px shorter on a phone. Checked in
headless Chrome at 1440, 1024, 768, 375 and 320px: every text node computes to
`rgb(255,255,255)` at 400 on `rgb(0,0,0)`, and nothing overflows. Shop Now on
the home hero still fits a 360×640 phone.

### 23 October 2026: booking page links; attendees never below 1

**The quiet WhatsApp links are graphite, not gold.** `CommonWhatsAppLink`'s
`quiet` variant was still `text-gold-deep` from before the restyle. The
footer had been overriding it to graphite, and the announcement bar to white.
It's now graphite with a graphite underline everywhere: on the booking page
("Prefer to arrange over WhatsApp?", "Enquire on WhatsApp", "Ask about the
next session"), the DIY and workshop forms, checkout's order summary and the
account page. The footer and announcement bar look the same as before.

**The booking page's closing links are 20% larger** (14.4px, from the
link's 12px): "Prefer to arrange over WhatsApp?" and the three "Enquire on
WhatsApp" links under *By appointment*.

**Attendees can't go below 1.** It was a plain number box, so 0 or −5 could
be typed or arrowed in and were only refused on submit (the API's `min:1`).
It's now a − / + stepper in a `field-group`:
- − is disabled at 1. + stops at the seats left in the chosen session, or at
  its full capacity once it's waitlisted.
- A typed number is rounded and brought into range when the box is left.
- Under the box it says "Up to N for this session".

Checked in headless Chrome at 375px: − at 1 does nothing, typed −5 and 0
become 1, 2.6 becomes 3, and + counts up. No upcoming sessions exist locally,
so the per-session maximum wasn't seen.

### 23 October 2026: mobile header row 25% taller

Below `md`, the header's main row (menu, logo, search, account, cart) is now
`min-h-[56px]`. It was 45px: the 44px tap targets plus the rule. The client
asked for 15% and then another 10% of the original. The icons and logo are
unchanged and stay centred. The whole phone header is 102px with the
announcement bar (was 91). Desktop is unchanged at 186px.

The home hero's Shop Now still lands on screen: its bottom edge is at 616px on
a 360×640 phone and 644px on a 375×667 one. The hero window's height cap
absorbs the difference.

### 23 October 2026: product card colour swatches work

The swatches on each `/shop` card were indicators only, so tapping one did
nothing, on a phone or anywhere. They're now buttons, and the chosen colour
drives the whole card:
- **The photo** changes to that colour's first photo (`colour_images`), with
  a short fade. The hover photo is that colour's second photo.
- **The colour name** under the title and the image's alt text follow.
- **Sizes** are checked against that colour's stock. A selected size it
  doesn't have is cleared.
- **Add to cart and Order on WhatsApp** use that colour. The WhatsApp message
  now says it ("…the Odeneho Collection in Blue, size 42"), on the product
  page too.
- **The card links to `/shop/{slug}?color=Blue`**, and the product page opens
  on that colour, with its photos.

Each swatch is a 32px tap target, with the dot still 20px. Checked in headless
Chrome at 375px with real touch events on Odeneho: Tan → Black → Blue each
swapped the photo, label, link and WhatsApp text, and the link opened the
product page on Blue. All 91 colour options in the catalogue have their own
photos.

### 23 October 2026: the shop's filter options come from the catalogue (API)

**`GET /products/facets`** (`App\Support\CatalogueFacets`) returns
`{ types: [{ value, label, count }], colors: [{ value, label, hex, count }] }`:
- **Types and colours** are only the ones active products have, most-used
  first.
- **A colour's `hex`** is the swatch most products are entered with for that
  name. A colour with no hex anywhere gets a neutral grey.
- **Values are what `?type=` and `?color=` take, and every count equals what
  that filter returns.** A test checks each one against the real filter.
- **Caching:** cached for 10 minutes and dropped whenever a product changes,
  alongside the mega menus.
- **Type names** ("Closed-Toe Shoes") now come from one place,
  `App\Support\ProductTypes`, shared with `MegaMenus`.

Today's catalogue: Slippers 25, Ahenema 13, Closed-Toe Shoes 2. Colours:
Black, Tan, Blue, Brown, Green, Red, Navy, White, Purple, Grey.

**Checked:** 637 backend tests pass (5 new in `CatalogueFacetsTest`). Every
facet count matched the filter against the local database. No migration.

### 23 October 2026: shop page on mobile; filters from the catalogue (storefront)

`/shop`, mostly as seen on a phone:
- **"Order on WhatsApp" is centred.** In a narrow card it wraps to two lines,
  which sat ragged-left. `CommonWhatsAppLink`'s boxed variants are now
  `text-center leading-tight`, wherever they're used.
- **Category checkboxes are 18px squares** (they were 32px with rounded
  corners) with a white tick when checked, and a quiet product count on the
  right. The row is still a 44px tap target.
- **Types and colours come from the catalogue** (`GET /products/facets`, on
  `feat/backend`). The fixed lists offered Accessories & Gift Cards,
  Merchandise, "Everyone", Sandals, Orange, Pink and Olive, which match
  nothing, and had no Purple. Four of their swatches were the wrong shade.
  The sidebar now shows only what products have, in the colours the products
  are entered with. A white swatch gets a hairline edge. The fixed lists stay
  as the fallback if the API can't be reached.
- **Every product loads.** The page asked the API for its default 12 per
  page and had no pagination, so 28 of the 40 products never showed on
  `/shop` (only through a filter). It now asks for 48, the API's cap, with
  **Load more** once the catalogue outgrows that.
- **The counts are now the real totals.** "N Products" in the sidebar and
  "Show N results" were the length of the loaded page (12).

Checked in headless Chrome at 375px: 40 cards load, the drawer says 40;
Slippers + Purple gives 1. The sidebar's per-option counts are
catalogue-wide, not narrowed by the other selected filters.

### 23 October 2026: home hero on phones pans across the three pairs

The hero photo is three pairs side by side. On a phone the full photo shrank
to a thin strip. Below `sm` (640px), `HeroSection` now shows it through a
window one pair wide, so the **white centre ahenema** fills the width. On
opening, the view pans to the right-hand pair, across to the left-hand one,
and back to the centre, **once** (about 6 s).
- It's a CSS animation, so nothing runs during SSR and no GSAP is involved.
- It's switched off under `prefers-reduced-motion`, which holds on the
  centre pair.
- The window's height is capped against the viewport, so **Shop Now stays
  on screen**. Checked in headless Chrome at 360×640, 375×667 and 390×844:
  the button's bottom edge is at 605, 633 and 670px.
- Tablet and desktop are unchanged.
- The crop assumes the hero is three equal pairs across. An admin-set
  `hero_image` of another shape would be cropped the same way.

### 23 October 2026: mega menus from the catalogue; tiles chosen in Content › Menus

The storefront header's four menus (Best Sellers, Sandals, Ahenema, Sale)
were one hard-coded template, with the same links and the same two Figma
images in every menu. Several links led to empty pages: `?type=sandals` (no
product has that type), Merchandise, and Top Rated (there are no ratings, so
the sort was ignored). They're now built from the database.

**Links: `App\Support\MegaMenus`, `GET /navigation/menus`.** Each menu is a
scope on the catalogue, written as `/shop`'s own query string and run
through `ProductFilter`, so a link only appears if it leads to products:
- **Styles:** the product types with active products in that menu (Slippers,
  Ahenema, Closed-Toe Shoes today). A one-style menu, like Ahenema, shows
  just "All Ahenema".
- **Shop for:** the departments present (Men's, Women's, Kids).
- **Featured:** New Arrivals, Best Sellers and On Sale (only when something
  is on sale), never repeating the menu itself, plus Customised Sandals
  (`/booking`).
- **"Sandals" is the whole range** (`/shop`), as agreed: everything the brand
  makes is a sandal.

**Images: Content › Menus (new admin page).**
- Each menu has two tiles. An editor (`content.write`: Staff and up) picks
  an image from the media library with the new `ContentMediaPicker`, then
  gives it a caption and a link. The link must be a storefront path, and the
  field suggests the menu's own links.
- An empty slot is **automatic**: it shows that menu's own product photo,
  best-selling for Best Sellers and newest otherwise, with different styles
  first. Nobody has to choose anything for the menus to look right.
- Interns can view the page but not save. Deleting an image from the media
  library empties its tile.

**Under it:**
- A new `mega_menu_promos` table: `menu`, `position`, `media_asset_id` (null
  on delete), `caption`, `link`.
- The built menus are cached for 10 minutes, and dropped whenever a tile, a
  product or a media asset changes.
- `docs/api-contract.md` documents both endpoints.
- Admin `.env`: `NUXT_PUBLIC_STOREFRONT_URL` (for the "view on storefront"
  link).

**Checked:**
- 632 backend tests pass, including 9 new in `MegaMenuTest`: links follow the
  catalogue, one-style menus, On Sale only when something is on sale,
  automatic tiles, a chosen tile and its deleted image, clearing a slot,
  in-site links only, a caption required, interns read-only, unknown menu 404.
- Against the local database as a Staff user: chose an image for Sandals'
  first tile, saw it on `/navigation/menus` with its caption and link, then
  cleared it and the product photo came back.
- The storefront header was checked in headless Chrome (storefront entry).
- The admin page builds but **wasn't clicked through in a browser**.

**To deploy:** run the migration. With nothing chosen, the storefront shows
product photos, so choosing tiles can come later.

### 23 October 2026: header mega menus come from the catalogue (storefront)

The header's four menus (Best Sellers, Sandals, Ahenema, Sale) are now built
by the API (`GET /navigation/menus`, on `feat/backend`, see that entry). They
used to be one hard-coded template, with the same columns and the same two
Figma images in every menu:
- **"Sandals"** pointed at `?type=sandals`. No product has that type, so it
  was an empty page.
- **"Merchandise"** and **"Top Rated"** led nowhere useful. There are no
  merchandise products and no ratings.
- **Ahenema** offered links to the other styles.

`composables/useMegaMenus.ts` fetches the menus once during SSR. The header's
desktop panel and mobile drawer both use them. The old template stays in
`utils/navigation.ts` as the fallback if the API can't be reached, with the
dead links removed. **Sandals now opens `/shop`**, the whole range, in the
header and the footer.

Checked in headless Chrome against the local API: Sandals shows Styles
(Slippers, Ahenema, Closed-Toe Shoes), Shop for (Men's, Women's) and
Featured, with one ahenema and one slippers photo. Ahenema shows only "All
Ahenema" under Styles, and its own photos.

### 23 October 2026: customers have a first and a last name

Sign-up asks for First name and Last name separately (storefront work on
`feat/storefront-pages`), so they are now stored separately.

**Database** (migration `2026_10_23_100000_split_customer_names`):
- `customers` gains `first_name` (required) and `last_name` (nullable).
- Existing rows are split at the first space: "Ama Serwaa Mensah" becomes
  Ama / Serwaa Mensah. A one-word name leaves `last_name` empty, which is
  why it is nullable.
- **`name` stays**, as the full name. The `Customer` model keeps it equal to
  `first_name` + `last_name` on every save. So everything that shows a
  customer's whole name reads it unchanged: notifications, Yango and DHL
  labels, the inbox, admin customer search, the password-reset email.
- A `name` set on its own is split into the two parts instead.
  `App\Support\PersonName` does both directions.

**API:**
- `POST /register` takes `first_name` and `last_name`, both required ("Enter
  your first name." / "Enter your last name.").
- A lone `name` from a storefront deployed before this is still accepted and
  split, so this API can go out first.
- `CustomerResource` (`/me`, login, register) and `AdminCustomerResource`
  return `first_name`, `last_name` and `name`.
- `docs/api-contract.md` updated.

**Admin:** `Customer` has `firstName` and `lastName`, and the customer page
shows them as rows.

**Checked:**
- 623 backend tests pass, plus 6 new in `CustomerNameTest`: two-part sign-up,
  each name required, the old single `name`, the full name following a
  changed part, a whole name split, and the split and join rules.
- Migrated locally: the existing row split correctly.
- A live sign-up as "Nana Ama" / "Serwaa" came back as first name "Nana
  Ama", which the old split-at-a-space could never get right.
- The admin and storefront both build.

**To deploy:** run the migration (`php artisan migrate --force
--database=pgsql_direct`). Merge this and `feat/storefront-pages` together:
the new storefront sends only `first_name` / `last_name`, which the old API
refuses.

**Not split:** the checkout's *recipient* name (`shipping_address.full_name`)
stays one box. It's who the parcel is for, which isn't always the account
holder, and couriers take it whole.

### 23 October 2026: sign-up phone is country code + number

The phone box on `/account/register` was one free-text field that guessed
Ghana from a leading 0 or +233. It's now two boxes, in the new
`FormsPhoneField`:
- **A narrow country-code picker** showing "GH +233". It is a native
  `<select>` laid over the box, so the list reads "Ghana (+233)", Ghana first,
  then every country A to Z.
- **The rest of the number.** The placeholder is "e.g. 241234567" for Ghana
  (written without the 0) and "Phone number" elsewhere.

`utils/phone.ts` holds the calling codes and the rules:
- If someone types the 0 anyway, or pastes "+233…", it's removed when they
  leave the box.
- The 0 is only dropped in countries that use it as a trunk prefix. In Italy
  or Côte d'Ivoire it's part of the number and stays.
- Ghana must be exactly 9 digits after +233. Other countries only get a
  plausible-length check.
- The number is saved as **E.164**, e.g. `+233241234567`. Earlier accounts
  hold whatever was typed.

Checked against nine inputs (Ghana with and without the 0 and pasted with
+233, too short, letters; UK, US, Italy, Nigeria). The form wasn't clicked
through in a browser.

**Dropdowns are square now.** `FormsFormField`'s select used the browser's
own look, which on macOS and iOS has rounded corners and its own arrow, so the
currency picker didn't match the inputs around it. It's now `appearance-none`
and `rounded-none` with the same chevron as the phone field. This is the
shared field, so the checkout country picker matches too.

**Text boxes with a button read as one control.** The newsletter's arrow and
the sign-in password's eye were a box and a button side by side:
- the eye button was 2px shorter than the box;
- the newsletter button had a black border against the box's grey one;
- the focus ring went around the box alone, in the browser's own blue.

A new `field-group` class (`assets/css/main.css`) puts one border round both,
makes the button full height with a hairline at the join, and draws one ring
round the whole group while either part has keyboard focus.

**First and last name on sign-up.** The single Name box is now First name and
Last name, side by side from 640px and stacked on phones (`given-name` /
`family-name` autofill). Since 23 Oct they are **stored separately too**: the
storefront sends `first_name` and `last_name`, the session carries both, the
account greeting uses `first_name`, and Settings shows the two. The API,
database and admin side is on `feat/backend` (see its entry). **Merge both
branches together:** this storefront needs that API, which also still
accepts the old single `name`.

**Show/hide password on every account form.** The sign-in eye button is now
the shared `FormsPasswordField`, used for both password boxes on sign-up and
on password reset as well as sign-in. Each box toggles on its own.

**The blue ring was site-wide.** The global `:focus-visible` rule set a ring
width and colour but no style, so browsers used their own `auto` style, which
is blue. It now sets `outline` as well, so keyboard focus everywhere shows the
intended graphite ring (white in dark regions, as before).

Checked in headless Chrome: both groups focused, with one solid graphite ring
around each.

**Not changed:** the checkout phone field still uses the old single box.
`FormsPhoneField` can replace it whenever wanted.

### 22 October 2026: sitemap lists every product and blog post

`server/api/__sitemap__/urls.ts` gave the sitemap only the legal and help
articles; `@nuxtjs/sitemap` can't find `[slug]` pages on its own. It now also
adds:
- `/shop/{slug}` for every active product, with `lastmod` from `updated_at`;
- `/blog/{slug}` for every published post, with `lastmod` from `published_at`.

Both come from the public API lists, which already leave out inactive
products and unpublished posts, so nothing hidden is advertised. It walks
every page of each list (products 48 per page, posts 24, each endpoint's own
cap). If the API is down, those entries are left out and the rest of the
sitemap still publishes.

Checked on a local production build against the local API: `/sitemap.xml`
has all 40 products, 3 posts, 5 legal and 3 help pages, and no account or
checkout pages.

### 22 October 2026: booking page names each workshop; DIY photos upload

**Sessions say which workshop they are.** `SessionPicker` showed only a date,
time and seats, so a customer couldn't tell a Sandal Sip & Paint from a Be a
Shoemaker for a Day. Each card now leads with the workshop's name from the
session's `workshop_type` (already in `GET /workshop-sessions`), with its
duration beside the time.

**DIY reference photos upload instead of going to WhatsApp.**
- The DIY form recorded only the photo's file name and asked the customer
  to send the photo on WhatsApp, though `POST /booking-uploads` has existed
  since 8 Sep.
- It now uploads the photo the moment it's chosen. The checks mirror
  `StoreBookingUploadRequest` (JPG, PNG, WebP or HEIC, up to 5MB), so a wrong
  file is caught at once.
- It shows a thumbnail (or the file name for HEIC, which browsers can't
  display), with **Remove**, and sends the stored `path` as
  `details.reference_image`. The admin's bookings screen already turns that
  into a viewable photo.
- Submit waits for an upload in progress. WhatsApp stays as the fallback when
  an upload fails or the hourly upload limit is hit.

**Checked against the local API:**
- a PNG uploaded and returned a path;
- a text file was refused with the server's message;
- a DIY booking saved with that path.

No upcoming sessions exist locally, so a session card with its name wasn't
seen.

### 22 October 2026: product page stock stays live while it's open

`useInventoryPolling` existed, but nothing used it, and it read only the
single `quantity_available` total, while the purchase panel needs stock per
size and per colour. Now:

- It polls `GET /products/{slug}/stock` every 20 s and returns the whole
  answer: per size, per colour and size, `in_stock`, and the badge.
- It pauses while the tab is hidden and catches up when it's visible again.
- A failed poll keeps the last answer on screen.
- A 404 stops it for good, which covers the design stand-in products.
- It skips the first poll, since the page has just loaded the same figures.

`pages/shop/[slug].vue` passes the result to `ProductPurchasePanel` as
`liveStock`. The panel now prefers **live per-colour** stock, then live
per-size, then the stock that came with the product. The old prop was
per-size only, and would have shown Tan 42 as available because Black 42
was. The colour swatch "sold out" mark and the gallery's stock badge follow
the live data too.

Checked: the endpoint's live figures (Black 42 dropped from 5 to 4 after the
morning's test sale) and the 404 for a stand-in slug. Not yet watched in a
browser while stock changes.

### 22 October 2026: customer accounts are live on the storefront

Work for the storefront views now happens on **`feat/storefront-pages`**,
branched from `main` after PR #48. The remote branch of that name was an
old one from 21 Aug and is fast-forwarded by this push.

`composables/useAuth.ts` faked every account action (a 600 ms pause, then
"Accounts aren't available yet"), long after the API side existed. It now
calls the real `web`-guard endpoints through `useApi()`, which does the
Sanctum CSRF handshake and sends cookies. `AUTH_ENABLED` is `true`. Guest
checkout is unchanged, and a signed-in customer's checkout is attached to
their account by the session, as before.

| Page | Now |
|---|---|
| `/account/login` | Real sign-in, the API's field errors under the fields, **Forgot your password?**, and back to `?redirect=` (in-site paths only) |
| `/account/register` | Sends name, email, phone, currency and `password_confirmation`. The API signs the customer straight in; "email already taken" shows under the field |
| `/account/forgot-password` (new) | `POST /forgot-password`. Says the same thing whether or not the email has an account, as the API does |
| `/account/reset-password` (new) | Where the reset email's link (`?token=…&email=…`) lands. Handles an incomplete link, an expired token (with "Get a new link") and success |
| `/account` | Signed in: "Hello, {first name}", the three latest orders, links. Signed out: unchanged, but **order tracking now works**: it looks up `GET /orders/{reference}` and opens the order only if the email matches the order's. A wrong number and a wrong email read the same |
| `/account/orders` | The real history (`GET /orders`), via a shared `AccountOrderList` |
| `/account/settings` | The customer's details from the session, read-only, because the API has **no profile-editing endpoint**. Says to message the team to change details. "Change password" goes to the reset flow. The address section explains addresses are per order (`customers` has no address) |

**Under it:**
- `plugins/auth.client.ts` restores the session once per visit
  (`GET /me`), without blocking first paint.
- `middleware/auth.ts` waits for that restore, then sends signed-out
  visitors from Orders and Settings to sign in, with `?redirect=`.
- The account nav has **Sign out**.
- `stores/auth.ts` carries the full `CustomerResource` (`id` is the
  string the API sends, which closes the old "id typed as string" note) and a
  `restored` flag, so `/account` doesn't flash the signed-out view at a
  signed-in customer.

**Checked against the local API** from the storefront origin, 16 of 16 calls:
- register (signed in) and duplicate email;
- `/me` and `/orders`;
- sign out, with `/me` and `/orders` then refused;
- wrong password, and sign in;
- forgot password, including the same answer for an unknown email;
- a bad token, then a reset with the token read from the real reset email
  in the mail log;
- the old password refused, and sign in with the new one.

The pages themselves were not clicked through in a browser.

**Still open:** profile editing needs an API endpoint (`PATCH /me`).

### 22 October 2026: search box placeholder

The header search box now reads "Find your next pair of ahenema..." instead
of "Search" (`frontend/components/layout/SearchPanel.vue`).

### 22 October 2026: storefront status badge shows words, not codes

`CommonStatusBadge` printed the API's raw value, so the order confirmation
page showed `pending`, `paid` and `inventory_conflict`. It now shows each word
capitalised, with no underscores: "Pending", "Paid", "Out For Delivery". The
formatting lives in `formatStatus()` in `frontend/utils/formatters.ts`, for
any other status shown to customers.

The admin's `UiStatusBadge` already shows sentence case ("Inventory
conflict", or its own labels such as "Stock conflict") and is unchanged.

### 22 October 2026: order confirmation confirms payment itself, without flicker

**Reported:** the order confirmation page "glitches" while it waits for a
Paystack payment to confirm. Three causes:

1. **The flicker.** Every 5-second poll called `useAsyncData`'s `refresh()`,
   which sets `pending` to true again, and the template's first branch was
   `v-if="pending"`. The receipt was replaced by the loading skeleton and back
   on every poll. Now the skeleton shows only on the first load (`firstLoad`).
2. **A dropped poll said the order didn't exist.** The fetcher turned any
   error into `null`, so one failed request showed "We can't show this order"
   until the next poll. The poll now writes the result only when the request
   succeeds, and schedules the next one after it finishes, so slow answers
   can't stack up.
3. **The real one: confirmation waited only for the webhook.**
   - `GET /orders/{reference}` only read the database.
   - `PaystackService::verify()` was written for exactly this case and was
     never called.
   - Locally, Paystack's webhook can't reach `localhost`, so a paid test
     order sat pending for the two minutes the page polls, then said "Your
     payment didn't go through".
   - In production, a webhook later than two minutes did the same to a
     paying customer.

   Now, while an order is pending on Paystack, that endpoint asks Paystack
   (at most once per 8 s per order, the current link's reference first, then
   the order's own) and records a successful payment.

**One recording path for both.** The webhook's recording moved from
`PaystackWebhookController` into `App\Services\Payment\PaystackPayments`.
- Both paths write the same `processed_webhook_events` key
  (`charge.success:<ref>`) in the same transaction as the order change.
  Whichever arrives first records the payment, and the other is a no-op, so
  `OrderPaid` still fires exactly once.
- The amount check, and the "paid twice" and "paid while cancelled" refund
  alerts, apply to both.
- The webhook controller is now the signature check plus a call into it.

**Seen working locally.** The 22 Oct test order `GCT-HHA4AXUTFLHH` was paid
in a browser and turned Paid at 11:41 UTC with no webhook (the processed
event was written by the poll). After a queue run, its pair moved from held
to sold, a shipment opened, the confirmation email was written, and a
WhatsApp "payment received" message went into the chat.

**Local development needs a queue worker** for any of that to follow a
payment: run `php artisan queue:work` beside `php artisan serve`.

**Paystack link lifetime:** the first test link is now paid, so only the
resent one (`…-2`, https://checkout.paystack.com/nu0ypod7tsss1an) is left to
check after 11:00 UTC on 23 Oct. **Open it, don't pay it:** paying it would
be a second charge for a paid order, and raises the refund alert by design.

**Tests:** 617, on SQLite and Postgres 16. The 6 new cases in
`OrderConfirmationVerifyTest` cover:
- confirming on the poll with no webhook;
- the 8-second limit;
- a later webhook changing nothing (one `OrderPaid`);
- a resent link's reference checked first;
- a short payment staying pending;
- non-Paystack orders never checked.

### 22 October 2026: WhatsApp checks before going live

**Where it stands.** Phases 0–4 are merged into `dev` (PR #45) and `main`
(PR #46). Production serves the new routes: from outside,
`/webhooks/whatsapp` answers 403 and `/whatsapp-orders` 405, where they used
to 404. **Whether the five 19 Oct migrations ran on production Neon can't be
seen from outside.** Check with
`docker compose -f docker-compose.prod.yml run --rm app php artisan migrate:status --database=pgsql_direct`
on the box, or by opening the inbox in the production admin. They ran
locally (batch 2).

**Local walkthrough: 18 of 18 inbox calls pass.** No browser was available,
so a script replayed the admin app's exact calls against the running local
API (cookie sign-in, CSRF), on two conversations seeded through the real
webhook processor. It covered:
- thread list, unread counts and the cart-code flag;
- opening a chat and marking it read;
- the four context-panel lookups;
- quick-reply filling;
- a reply inside the window, and the refusal outside it;
- automation settings;
- the order builder and the delivery quote;
- a real **Paystack test** order;
- a resent link.

The queued sends then went `queued` → `sent` through the logging client, and
the order held its pair as a `whatsapp`-channel hold for 24 hours. Screens
still to be clicked through by a person.

**Fixed: the order builder had no delivery pin.** An Accra address in the
builder therefore always took the flat Ghana rate, and Yango (which needs
coordinates) couldn't be booked for it. Customers share their location on
WhatsApp, and the inbox already stores its latitude and longitude, so:
- the builder now pre-fills the pin from the newest location shared in the
  chat (`prefill.location`), says where it came from, and lets staff clear
  it;
- with no shared location, it says how to get one.

**Distance pricing still needs the Accra polygon** (checklist item "Confirm
the Accra delivery area"). Until one is uploaded, every Ghana address takes
the regional rate, pin or not. A test proves an order with a shared pin
lands in the Accra zone once the polygon exists.

**Paystack link lifetime: being measured.** Two test links were made at
11:20 UTC on 22 Oct (`GCT-HHA4AXUTFLHH` and `-2`). Paystack's verify API
reports both as `abandoned`, its word for unpaid. Paystack blocks scripted
requests to checkout pages, so a person opens both links in a browser after
11:00 UTC on 23 Oct. If they no longer open, a 24-hour hold outlives its
link, and Resend link (or Paystack's Payment Requests) is the answer.

**Rehearsal guide: `docs/deploy/whatsapp-rehearsal.md`.** It runs against
the local API through a tunnel, so test chats never reach production. It has
two rounds:
- **A, Meta's free test number:** inbound messages, ticks, replies, the
  window, templates, the Pay button and STOP.
- **B, a spare SIM in the WhatsApp Business app with coexistence:** phone
  replies, history import and contact names. The test number is API-only, so
  it can never produce coexistence events. Round B is the only way to confirm
  those payload shapes before the brand number.

To support it, `WHATSAPP_LOG_PAYLOADS=true` (off by default; never in
production) records each verified raw webhook body to
`storage/logs/whatsapp-payloads.log`, kept for 7 days. The guide has a table
of every field path the processor reads, to check against those bodies.

**Tests:** 611, on SQLite and Postgres 16.

### 19 October 2026: WhatsApp phase 4 — semi-automated messaging

This completes the WhatsApp plan (phases 0–4). What's left for it is in
"What is left to do → WhatsApp" below and in decision 49.

**Automatic replies (`AutoReplies`, run on each customer message). Both are
off until an Admin switches them on.**
- **Greeting:** §14's greeting (`whatsapp_greeting`), on a contact's first
  message or the first after 30 days of silence.
- **After-hours note:** outside business hours, **once per closed spell**, so
  three messages overnight get one note. Never sent if a team member (in the
  inbox or on the phone) replied in the last 30 minutes, whatever the clock
  says. Never alongside the greeting, which already gives the hours.
- **Hours are structured** (`site_settings.whatsapp_hours`, ISO days plus
  open and close in GMT; `App\Support\BusinessHours`), seeded from §14:
  Monday – Saturday, 9:00 AM – 5:00 PM. `business_hours` remains display
  copy.
- The after-hours text is the owner's own, or a default that quotes the
  hours.
- Nothing automatic goes to anyone who replied STOP.
- **Why off by default:** with coexistence, the WhatsApp Business app on the
  brand phone may already send its own greeting and away messages. The
  settings screen says to turn those off first, or customers are greeted
  twice.
- Settings: inbox → "Automatic replies" tab, `GET|PUT /admin/inbox/automation`
  (write needs `inbox.automation`, Admin and up).

**Order and booking updates on WhatsApp: `WhatsAppChannel`,** a third channel
in `NotificationChannelFactory` beside email and SMS. It adds no triggers. It
joins the existing ones: order placed, order dispatched, booking submitted,
booking confirmed, waitlist promoted.
- **It only reaches customers who have written to the brand on WhatsApp**
  (matched by phone) and haven't replied STOP. WhatsApp requires opt-in for
  business-initiated messages, and a website checkout gives it for email and
  SMS, not WhatsApp.
- Inside the 24-hour window, the SMS wording goes as plain text (free, and
  already short).
- Outside it, the approved template named in `config/whatsapp.php`
  (`order_confirmed`, `order_dispatched`, `booking_confirmed`,
  `waitlist_place_open`, each with its documented body values).
- With no such template, nothing goes on WhatsApp; email and SMS still go.
- **This partly closes decision 46.**

**Quick replies** (`quick_replies`, `QuickReplyRenderer`):
- In the reply box: chips above it, or type `/` and a shortcut (`/hours`,
  `/returns`…). Enter takes the first match.
- **Slots are filled on the server from the chat:** first name, the linked
  order's number, status, total and tracking, the published delivery time for
  its destination, the return window, the next workshop with places left, and
  the hours. A slot with nothing to fill it shows as `[order number]` and the
  sender is told, rather than a sentence going out with a hole in it.
- Six are seeded, worded from §7, §14 and §21.
- Written on the inbox "Quick replies" tab (`inbox.templates`, Admin and up);
  used by everyone at the inbox. The four fixed chips the composer used to
  hard-code are gone.

**Deviation from the plan:** product price and stock slots aren't in quick
replies. A reply would need a product chosen per use, and the Stock tab
(phase 2) already inserts exactly that line.

**Tests:** 607 passing, on SQLite and Postgres 16. The 15 new cases in
`WhatsAppAutomationTest` pin the clock to a known Tuesday and Sunday in
Accra and cover:
- off by default;
- the greeting on a first message and after 30 days;
- after-hours once per spell, across a weekend and a new evening;
- no note while a team member is replying;
- only the greeting on a first message after hours;
- nothing to someone who replied STOP;
- only an Admin can change the automatic replies, and the hours are
  validated;
- an order update to a chatting customer, and nothing to someone who never
  wrote;
- a template outside the window, or nothing without one;
- a booking confirmation;
- quick-reply slot filling, unfillable slots, and the next workshop;
- quick-reply write permission and unique shortcuts.

### 19 October 2026: WhatsApp phase 3 — Order on WhatsApp

A WhatsApp order is now a real order, in the same table, with the same stock
holds, ledger, payment and fulfilment as a web order. It just starts in a
chat.

**From the storefront: carry the cart into the chat.**
- "Order on WhatsApp instead" (cart drawer), "Continue on WhatsApp"
  (checkout) and "Prefer to order via WhatsApp?" (product page, once a size is
  picked) first `POST /whatsapp-orders`.
- That saves the cart as a **draft** under a short code (`WA-7KQ2MP`, the
  same no-O/0, no-I/1 alphabet as order numbers), appended to the message as
  `Order code: WA-7KQ2MP`.
- **A draft holds no stock.** The endpoint is public, and one that held stock
  for hours would let anyone empty the shelf.
- The WhatsApp tab opens inside the click, so popup blockers allow it, and
  goes to WhatsApp once the code is back. If saving fails or takes over
  2.5 s, the customer still lands in WhatsApp with the old message.
- When the customer's message arrives, `LinkWhatsAppOrderDraft` finds the
  code (any case) and links the chat to the cart. The thread then shows
  "Ama sent a cart from the website · Build the order".
- Unused drafts are pruned after 7 days (`PruneWhatsAppOrderDrafts`, daily
  at 03:45).

**In the inbox: the order builder.** "New order" in the thread header,
"Build the order" on that banner, or the cart icon on any size in the Stock
tab opens it:
- the lines, with live sellable stock and a reason when a line can't be sold
  as it stands;
- GHS or USD;
- name, email, phone and address, prefilled from the account or last order;
- a delivery price from the same `/checkout/shipping-quote` the storefront
  uses.

"Place order and send link" calls `CheckoutSessionService::create()`, which
now takes `channel`, `hold_minutes`, `created_by_admin_id` and
`whatsapp_conversation_id`. That is the same re-pricing, FX lock, per-order
stock holds and Paystack session as a web checkout.

- The **hold lasts `site_settings.whatsapp_hold_hours`**: default 24,
  1–72, set by an Admin on `/settings/whatsapp` under "Orders on WhatsApp".
- The link goes into the chat as a **"Pay GH₵900.00" button** under the
  order lines, the total and when the hold ends.
- Outside the 24-hour window it goes as the approved **`payment_link`
  template** instead. If there is none, the order still stands and the
  builder hands back the link to pass on.
- **Paying runs the ordinary paid path** (`OrderPaid` → stock finalised, a
  shipment opened, confirmation sent), so the order then sits in Orders like
  any other, with its WhatsApp badge.

The Customer tab shows pending WhatsApp orders with **Resend link** and
**Cancel**:
- **Cancel** releases the stock at once.
- **Resend link** opens a *fresh* Paystack transaction. Paystack documents
  no lifetime for its links, and a reference can't be reused, so the new
  one is `GCT-…-2`, `-3`…, recorded as `payment_reference`.

**Payment safety changes, which affect every order:**
- `PaymentGateway::createSession()` takes an optional reference.
- The Paystack webhook matches an order by `reference` **or**
  `payment_reference`.
- A payment the order can't keep now raises a new
  **`OpsAlert::paymentNeedsRefund`** (email or SMS to ops) instead of being
  dropped silently. That covers a second payment through the other link of a
  resent order, and a payment on a link for a cancelled order. Both charges
  are real, so a person refunds one in Paystack.

**An email is required to place a WhatsApp order.** Paystack won't open a
payment without one, and the confirmation goes there. The builder prefills
it when it can.

**For the client (decision 49):** a `payment_link` utility template, with
four body values in this order: first name, order number, total, link. Its
name can be changed with `WHATSAPP_TEMPLATE_PAYMENT_LINK`.

**Tests:** 592 passing, on SQLite and Postgres 16. The 18 new cases in
`WhatsAppOrderTest` cover:
- the draft: resolved from a slug and size, holds nothing, refuses an unknown
  size;
- code linking: case-insensitive, with expired codes ignored;
- builder prefill, and stock problems shown;
- placing: the configured 36-hour hold, the WhatsApp channel on the hold and
  movement, the Pay button and its link, the draft marked converted;
- paying through the dev fake gateway: stock finalised, shipment opened;
- refusals: not enough stock (nothing held), a missing email;
- outside the window: the template, or no template with the link handed back;
- interns refused;
- cancel releasing at once, and twice refused; a web order refused;
- a resent link as a fresh Paystack reference, either link able to pay, and a
  refund alert on the second payment;
- a refund alert on a cancelled order;
- pruning;
- the hold setting's bounds and capability.

`Http::preventStrayRequests()` is on in this file.

### 19 October 2026: WhatsApp phase 2 — answer from the chat without leaving it

The inbox has a third column: a **context panel**. From `xl` it sits beside
the thread; on smaller screens it slides over from a button in the thread
header. Its four tabs answer what customers ask most, without navigating
away. Every row can be **inserted into the reply** as a short line in the
§7 customer-service voice. Inserting never sends anything.

| Tab | What it shows | API |
|---|---|---|
| **Customer** | The contact, their customer account if one has this number, their last 10 orders (with status, items, tracking, and "linked to this chat") and bookings. Guest orders and bookings are found by the phone on the address or the booking, matched like the inbox matches contacts, so "024 555 1234" counts and a number that only ends the same way doesn't | `GET /admin/inbox/threads/{id}/context` |
| **Stock** | Search by name or SKU. Each product shows GHS and live-derived USD prices and its storefront link; each size and colour shows its **sellable** count (on the shelf minus held for orders awaiting payment, so a WhatsApp customer's 24-hour hold counts). Inactive products are flagged. Refreshes every 30 s while open | `GET /admin/inbox/lookup/stock` |
| **Events** | Sessions in the next 60 days with places left and the waitlist count; the by-appointment experiences; the latest News & Events posts | `GET /admin/inbox/lookup/events` |
| **Info** | Business hours, delivery times, returns and refunds, delivery rates, production times and payment methods | `GET /admin/inbox/lookup/info` |

**Every tab needs the capability its data needs elsewhere** (`customers.view`,
`inventory.view`, `bookings.view`), as well as `inbox.view`. The API enforces
this, and the panel hides tabs the account can't use. The panel is not a way
round a permission.

**Policies are quoted word for word, from one place:
`App\Support\PublishedPolicy`.** It transcribes §8, §13 and §21 (return
window, refund days, size exchange, custom and sale items, handmade
variation, unavailable-after-purchase, delivery bands, payment methods),
building on the existing `ReturnPolicy` and `DeliveryEstimates` constants.
Phase 4's quick replies will read from it too, so a WhatsApp answer can never
quote a different window from the website.

**Deviation from the plan:** stock lookup is its own endpoint, not a `q`
filter on `/admin/inventory`. That endpoint returns inventory rows without
prices, photos or storefront links, and the panel needs all three, grouped
by product.

**Fixed in passing:** the thread compared the 24-hour window with
`useFormatters().now`. That switches to the fixed fixture clock once any
screen falls back to fixtures (the dashboard's activity feed still does), so
after visiting the dashboard, a live chat could show its window open or
closed against the wrong time. Live threads now use the real clock. Inserting
into a chat whose window has closed explains why, rather than doing nothing.

**Tests:** 574 passing, on SQLite and Postgres 16. The 7 new cases in
`WhatsAppContextPanelTest` cover:
- guest orders found by a local-format phone, and a number that only shares
  its last four digits left out;
- a contact with no account;
- sellable stock net of a WhatsApp hold, in GHS and USD;
- inactive products flagged and sorted after active ones;
- remaining places and the waitlist, with past sessions and drafts left out;
- policy text checked word for word against the brand document;
- guests refused.

### 19 October 2026: WhatsApp phase 1 — the inbox is real

`/inbox` no longer runs on fixtures. Backed by the WhatsApp Cloud API, it
receives every message to the brand number, shows replies typed on the brand
phone, and sends from the admin. Until the client connects the number
(decision 49) it runs end to end on a **logging stand-in** that sends nothing.
Each such reply is marked "Not delivered: WhatsApp isn't connected", and a
banner says so. The fixture banner shows only when the API itself isn't
answering.

**Receiving: `/api/v1/webhooks/whatsapp`.**
- GET answers Meta's verify challenge with `WHATSAPP_VERIFY_TOKEN`.
- POST checks `X-Hub-Signature-256` against `WHATSAPP_APP_SECRET`. With no
  secret, everything is refused.
- The work is queued (`ProcessWhatsAppWebhook`, run by
  `WhatsAppWebhookProcessor`), so Meta gets its 200 at once.
- Handled: customer messages (text, media, location, buttons, reactions),
  delivery statuses, **coexistence echoes** (`smb_message_echoes`: a reply on
  the phone shows in the thread as "Sent from the brand phone" and clears
  unread), the one-off **history import** (`history`: stored without marking
  anything unread), **phone contact names** (`smb_app_state_sync`), and
  template approvals and rejections.
- Media goes to `r2-private` (`DownloadWhatsAppMedia`) and is only ever shown
  through a 10-minute signed link.
- A contact is matched to a `Customer` on phone number. `App\Support\PhoneNumber`
  reads "024 555 1234" and "+233 24…" as the same number. A number shared by
  two customers is left unlinked.
- STOP and START opt a contact out and back in.

**Deviation from the plan: no `processed_webhook_events` for WhatsApp.**
Idempotency is per message instead. `wamid` is unique, so a replay inserts
nothing, and a delivery status only ever moves forward (a late `delivered`
can't undo `read`). That is stricter than per-delivery dedupe, because Meta
can re-batch messages across deliveries.

**The coexistence payload shapes are unconfirmed.** They are written from
Meta's partner documentation (360dialog). Meta's own reference wasn't
reachable. Confirm the field names against real deliveries on Meta's test
number before the brand number is connected.

**Sending: `WhatsAppOutbox`.** Every send goes through it and is checked
before it is queued, so a refusal is an immediate 422 in plain words with a
`reason`:
- free-form text only inside **24 hours** of the customer's last message,
  otherwise `service_window_closed`;
- outside the window, only an **approved template**, with its `{{1}}` values
  filled;
- no template or automation to a contact who replied STOP (`opted_out`).

`SendWhatsAppMessage` retries throttling and outages three times. A
permanent error (for example, not on WhatsApp) fails the message at once,
with WhatsApp's reason shown under the bubble.

**Interns draft, Staff send.** An intern's reply is stored as a draft in the
thread. Anyone with `inbox.reply` can edit it and send it. The sender is
recorded as `sent_by` and the intern as `drafted_by`. An intern can discard
only their own drafts.

**Admin screens:**
- `pages/inbox.vue` polls with a new `usePolling` composable (paused while the
  tab is hidden, per the README): the list every 15 s, the open thread every
  5 s, asking only for new or changed messages.
- `MessageThread.vue`:
  - status ticks (queued → sent → delivered → read, or failed with the reason);
  - who sent each reply, and labels for phone and automatic messages;
  - drafts with Send, Edit and Discard;
  - a countdown in the window's last four hours;
  - outside the window, a **template picker** in place of the text box, with
    a live preview;
  - Assign to me, archive or reopen, set the topic, and link an order by
    number.
- The sidebar's unread badge is now live: 30 s polling, plus the inbox page.
- `/settings/whatsapp`:
  - It reports the real connection: masked IDs, the webhook URL to paste into
    Meta, whether the app secret and verify token are set, and when the last
    webhook arrived.
  - **Fixed in passing:** neither Save button on that page did anything. The
    deep link (number, message, hours) and the greeting now save to
    `PUT /admin/site-settings`.

**Capabilities**, in both `AdminCapability` and `permissions.ts`:
- `orders.create` (Staff and up, for phase 3);
- `inbox.automation` (Admin and up, for phase 4);
- `settings.integrations` (Super Admin only, §18 "Integrations").

**Config:** `config/whatsapp.php`, plus six `WHATSAPP_*` env vars in
`.env.example` and `docs/deploy/contabo.md`. The deploy doc also notes that
Cloudflare must not challenge Meta's webhook requests.

**Tests:** 567 passing, on SQLite and Postgres 16. The 29 new cases in
`WhatsAppInboxTest` drive the real webhook with signed payloads and cover:
- verification, and forged or unsigned deliveries;
- replays, and a different phone number;
- customer matching from a local-format number;
- STOP and START;
- media into the private bucket;
- out-of-order statuses;
- echoes, history, and contact sync;
- template status;
- the thread shape the admin reads, and polling with `after`;
- sends inside and outside the window;
- templates, and the opt-out refusal;
- intern drafts and Staff sending them;
- draft ownership;
- assign, link and archive, with reopening on reply;
- real Cloud API request bodies, and permanent errors;
- template sync;
- the new capabilities.

**Not yet checked in a browser.** The admin builds, and every endpoint the
page calls is tested, but nobody has clicked through `/inbox` against a
running API yet. Do that before relying on it.

### 19 October 2026: WhatsApp becomes a full sales channel — phase 0, per-order stock holds and a stock ledger

**The client's decision.** WhatsApp is to be integrated deeply, not just linked.
Customers can move an order to WhatsApp at any point; the team replies from a
live inbox in the admin; and every WhatsApp order, stock hold and stock
movement lands in the same database and admin screens as a web order. This is
a **scope expansion beyond README Feature 6** ("deep link, no API
integration"). It also settles the inbox part of decision 28: the inbox is
WhatsApp thread history. Decided with the user on 18 Oct:

1. **Coexistence onboarding.** The brand number stays in the WhatsApp Business
   app on the phone and is also connected to the Cloud API. Replies typed on the
   phone come back to the API as echoes and appear in the admin thread.
2. **WhatsApp orders are paid by Paystack link only**, sent in the chat. There
   is no manual "mark paid"; §13 names Paystack and nothing else.
3. **How long a WhatsApp order holds stock is an admin setting** (default 24 h).
4. **First-build automation:** the §14 greeting and an after-hours reply,
   order and shipping status templates, and quick replies filled with live
   data. AI-drafted replies are out of scope.

The plan has five phases: 0 groundwork, 1 Cloud API and live inbox, 2 the
chat's context panel (stock, events, info), 3 Order on WhatsApp, 4 automation.
**Phase 0 is this change** and needs no Meta account.

**Why phase 0 had to come first: stock holds are now one row per order.** A
variant's holds used to be one counter (`quantity_reserved`) with one expiry
(`reservation_expires_at`), and a new hold could only *extend* that expiry. A
24-hour WhatsApp hold on a size would therefore keep every abandoned
15-minute web checkout on the same size held for 24 hours too. Now:

- **`stock_holds`** has one row per order per variant, each with its own
  `expires_at`, plus `released_at` (with `release_reason` `released` or
  `expired`) and `finalized_at`.
- **`quantity_reserved` stays**, and equals the sum of the active holds. It is
  recounted under the item's row lock after every change, so every reader of
  `sellable_quantity` (storefront, polling, admin) is unchanged.
- **`inventory_items.reservation_expires_at`** is now display-only: the latest
  active expiry.
- **`reservations_cleared_at` is dropped.** It existed only so a late payment
  could tell whether a wipe of the shared counter had taken its hold, and a
  hold row now says that itself. The late-payment rules are unchanged:
  - paid after the hold lapsed → sold from the shelf if a pair is free
  - nothing free → `inventory_conflict`
  - other customers' holds are never touched
- **`InventoryReservationService` API changed:**
  - `reserve()` takes the order.
  - `release(item, qty)` is replaced by `releaseOrder(order)`.
  - `finalize()` takes the order instead of its expiry time.
  - `releaseAllExpired()` returns the number of holds released, not items.
- **Deploy-time backfill.** The migration gives every pending order with an
  unexpired hold a row per line, and resets each item's counter to the sum of
  those rows. Anything else in the old counter belonged to a hold that had
  already run out.

**Every stock change is logged: `inventory_movements`.** It is append-only:
`hold`, `hold_released`, `hold_expired`, `sale` and `adjustment`, each with
the deltas, the counts after the change, the channel, the order, and the admin
who did it. It is written in the same transaction as the change, by the
reservation service and by the admin recount (`PATCH /admin/inventory/{id}`,
which now takes an optional `note`). Changing only the threshold is not a
movement. It is readable at `GET /admin/inventory/{id}/movements`
(`inventory.view`, so interns too), and in the admin's Adjust stock modal,
which has a new **History** tab and a **Reason** field.

**Orders know their channel.** `orders.channel` (`web` default or
`whatsapp`), `whatsapp_conversation_id` (a plain column for now; it gets its
foreign key with the inbox tables in phase 1) and `created_by_admin_id`. The
admin orders list has a channel filter and a WhatsApp badge, `?channel=` works
on the API, and `/admin/dashboard/metrics` adds
`orders_this_week_by_channel`. The reference generator moved from
`CheckoutSessionService` to `App\Support\OrderReference`, so the WhatsApp
draft codes in phase 3 use the same no-O/0, no-I/1 alphabet.

**Tests:** 538 passing, on SQLite and on Postgres 16 locally. The new cases:

- A 15-minute and a 24-hour hold on one variant expire independently.
- `releaseOrder` frees only its own order's holds.
- The lapsed-payment paths are covered at service level.
- The ledger sequence and its deltas are checked.
- A recount is logged with who made it and why; a threshold-only change is not.
- History access: interns can read it, guests can't.

The Paystack late-payment tests now build their holds through the service
instead of writing the counter directly.

### 18 October 2026: catalogue photos go to R2; the admin can upload and view product photos

The client's photo folders on Drive (Ahenema, Shoe, Slippers) can now be
published to R2 with a repeatable, two-step import. The Python half and its
procedure (`scripts/catalogue/`) are git-ignored and live on Kirk's laptop
with the photos; ask him for them.

**Admin photo upload (new).** The product page's Photos section now has
"Add photo" per colourway and a remove button on each photo, backed by
`POST`/`DELETE /admin/products/{id}/photos` (`products.write`). An upload is
named and stored exactly like an imported photo: cropped to 1500×1667,
WebP, `catalogue/{slug}/{n}-{colour}-{hash}.webp` in R2, with a media-library
row. Both paths go through `App\Support\Catalogue\CataloguePhoto`, so they
can't drift. `images` on the product endpoints can now only reorder or remove
(no typed-in paths), so the convention holds for every product, new or old.

**Viewing photos in the admin (new).** `UiLightbox` shows a photo full-screen
inside the app, with arrows/keyboard to step through and Esc to close. The
product page's thumbnails open it instead of a new tab, and the media library
now shows real thumbnails (it showed an icon) that open it too. Imported
photos show "Catalogue import" as their uploader.

1. **`scripts/catalogue/cutout.py`** runs locally in Python, and the photos
   never leave the machine. For each photo:
   - rembg's **BiRefNet** model removes the background;
   - the result is placed on the storefront grey (`#F5F4F4`) in the 9:10
     product-card frame (1500×1667), with a soft contact shadow;
   - a `review.html` sheet shows the original, the cut-out and the framed
     version side by side.

   A pilot on five existing photos gave clean masks, including toe loops and
   white leather on grey.
2. **`php artisan catalogue:import-media <dir>`** publishes the framed photos.
   It uploads them to the media disk as `catalogue/{slug}/{n}-{colour}-{hash}.webp`.
   It never uses a `products/…` key, because MediaUrl reads that prefix as a
   storefront path. It then points `images`/`colour_images` at them.
   - **Safe to re-run:** it uploads only changed photos, offers `--dry-run`
     and `--only=slug`, and checks every photo before writing anything.
   - **Backup:** a file is written before every run, and `--restore` puts the
     old photos back.
   - **Existing products:** besides their photos, they take the fixture's
     category, product type and any colour they don't have yet (a colour is
     only added, never removed, with its own inventory rows: 0 stock in
     production). Price, name, materials and stock are left alone, and the
     dry run lists every such change.
   - **New styles:** one missing from the database, such as the Ahenema
     styles, is created from its products.json entry, with 0 stock in
     production.
   - **Production run:** from the laptop, with a throwaway
     `backend/.env.production`.

**What it reads:** each products.json entry's new `source` block, which maps
the client's file names to their order and colour. A photo marked
`"background": "keep"` publishes the original instead of the cut-out.

**Re-seeding:** `ProductSeeder` now goes through a shared
`App\Support\Catalogue\ProductUpserter`, and leaves a product's photos
alone once they are media-disk keys. So `db:seed` no longer puts
`/products/…` back.

**Tests:** 10 new ones in `tests/Feature/CatalogueImportMediaTest.php` and
8 in `tests/Feature/AdminProductPhotoTest.php`. Full suite: 531 passing. `phpunit.xml` now blanks the `PAYSTACK_*` keys:
three checkout/admin tests had started calling the real Paystack because a
developer's `.env` held a live key.

**Run on the real photos (18 Oct):**
- **The download:** 96 product photos and 40 price sheets. The sheets are
  photos too, and `cutout.py` skips them.
- **The cut-outs:** all 96 came out clean, checked one by one. Masks hold up
  on strap gaps, black leather, beads and white pairs.
- **The 28 existing styles:** each photo was matched to the one already on
  the site, so their order and colours carry over unchanged.
- **The 12 new Ahenema styles** were added to products.json from the client's
  sheets: Adehye, Ahotoso, Anigye, Asanteni, Asew Preman, Kentehene, Nana,
  Obrempong, Osagyefo, Otumfour, Preman Ahenema and Sikapa.
  - Prices are ₵500–600. Sizes are 36–45, or 36–42 for the three women's
    styles. Materials are in the sheet's order.
  - "Unisex" is stored as `["mens","womens"]`, as for Ohene.
  - Colours are named from the photos with the catalogue's existing colour
    names: the footbed where colourways differ by footbed, the strap where
    they differ by strap. Two-tone pairs are a judgement call.
  - `ProductSeeder` skips entries with no committed photos, so these styles
    exist only once the import has created them with their photos.
- **Local import:** 40 products and 96 photos.
- **Decided 18 Oct (Kirk):**
  - **Opanyin gets a third colourway, Grey** (`#A39D91`, the woven upper of
    `IMG_4416`), with a committed storefront photo `3-grey.webp` like its
    other two.
  - **Ohene moves to Ahenema** (category and product type), as the client's
    Drive files it. Slippers is now 25 styles.
  - The colour names read off the photos stand as they are; they can be
    renamed in the admin.

- **The shop shows the client's original photos, not the cut-outs.** Every
  photo in products.json is `"background": "keep"`: the Drive original,
  cropped to the 9:10 card, on R2. Kirk chose this after seeing the cut-outs
  live. `cutout.py` and the cut-outs remain for later; switching back is a
  matter of dropping the `keep`s and re-running the import. (Ohene was the
  first `keep`: its cut-out lost the white footbed's toe edge.)

**Production runs (18 Oct), from the laptop:**
1. 16:40, with cut-outs: 40 products, 96 photos.
2. 17:17: someone ran `php artisan db:seed` on the server. The deployed
   seeder is the committed one, which predates `ProductUpserter`, so it put
   27 styles back on `/products/…` photos and undid Ohene's move and
   Opanyin's Grey. **Don't run `db:seed` on the server until this change is
   deployed**; the new seeder leaves imported photos alone.
3. After that, with originals: all 40 products back on R2, Ohene in
   Ahenema, Opanyin with Grey.

Backups for `--restore` are in `backend/storage/app/catalogue-import/` on
Kirk's laptop, one per run.

**Waiting on a person:**
- **Stock:** the 12 new Ahenema styles and Opanyin's Grey start at 0 in
  production and show as sold out until counts are entered in the admin.
- **`backend/.env.production`** on Kirk's laptop holds production secrets;
  delete it once a restore is no longer wanted.

**Deploy fix (18 Oct):** the first deploy of this change returned 502 from
`web`. Only `app`'s image changed, so `up -d` recreated `app` on a new
address while nginx, which had looked `app` up once at start, kept calling
the old one. `docker/nginx.conf` now re-resolves `app` through Docker's DNS
(`resolver 127.0.0.11`), so a deploy no longer needs `restart web`. Upload
limits went from 12 MB to 16 MB (nginx and php.ini) to fit 15 MB product
photos.

**Local setup for the photos:** run `php artisan storage:link` once, or
`/storage/catalogue/…` returns 403.

**Domain:** R2's public domain is `images.goldcoasttokota.store`, not
`media.` (`docs/deploy/contabo.md` is updated).

### 15 October 2026: the API is dockerized, on the Contabo box shared with IRIS

The Contabo server isn't empty. IRIS production runs there (`207.180.237.21`),
and its Docker Caddy owns ports 80/443, so the old runbook (host nginx on 443,
a Cloudflare Origin Certificate) couldn't work as written. The API now runs in
Docker. `docs/deploy/contabo.md` is rewritten for this, worked out with whoever
runs IRIS:

- **`backend/Dockerfile`** replaces the Render-era `artisan serve` image. It
  has two targets: `app` (PHP 8.3 FPM on Alpine; also runs the worker and
  scheduler) and `web` (nginx serving `public/`). Helpers are in
  `backend/docker/`: nginx.conf, php.ini (16M uploads since 18 Oct, opcache) and an
  entrypoint that caches config/routes/events from the mounted `.env` on every
  start. Local development still uses `php artisan serve`.
- **`backend/docker-compose.prod.yml`**, project `tokota`, in
  `/opt/tokota/backend`, runs `app`, `web`, `worker`
  (`--queue=shipping,default`), `scheduler` (`schedule:work`) and `redis`
  (append-only, no password, private network). It publishes **no ports**.
  IRIS's Caddy reaches `web` as `tokota-api:80` over a shared external
  Docker network, `edge`. Every service has a `mem_limit` (about 1.7 GB in
  total) so it can't starve IRIS.
- **DNS for `api` is grey-cloud now**, not proxied. That matches IRIS: the
  IP is already public, so proxying hid nothing and only added a certificate
  and a list of IP ranges to maintain.
- **New: `config/trustedproxy.php` (`TRUSTED_PROXIES`).** PHP only ever
  hears from the stack's nginx, so Laravel has to trust it. Otherwise every
  customer would share one IP for the 120/min rate limit, and HTTPS wouldn't
  be detected. Production sets the private ranges. It's empty locally, which
  means trust nothing. `tests/Feature/TrustedProxyTest.php` covers it.
- The IRIS-side change (Caddy joins `edge`, plus a Caddyfile site block with
  no `log` directive, so Tokota's 5xx errors don't page IRIS's Telegram) is
  drafted in the IRIS repo. Recreating Caddy drops both sites for 1–2 s.
  **The DNS record has to resolve before it goes live**, or Caddy's ACME
  retries page IRIS.

**Waiting on a human:** the Neon strings and other secrets in the box's
`.env`, the `goldcoasttokota.store` DNS zone and R2 buckets on Cloudflare, and
a quiet window to recreate IRIS's Caddy.

### 11 October 2026: `db:seed` works locally again

`DatabaseSeeder` applied its 12-character rule for the first admin's password
everywhere, but the local password is `password` (8 characters). So
`php artisan db:seed` could only succeed in production. The rule now applies
in production only, where `SEED_ADMIN_PASSWORD` is still required.
`tests/Feature/DatabaseSeederTest.php` covers both cases.

**Local database.** Postgres 16 in Docker (container `gct-postgres`, port 5432,
trust auth, database `gold_coast_tokota`), which matches `.env.example` as it
stands. Setup:
1. `cp .env.example .env`
2. `php artisan key:generate`
3. `php artisan migrate --seed`

That gives 28 products, the 16 shipping regions and
`admin@goldcoasttokota.store` / `password`.

**The 4 `AdminAuthTest` failures** noted in the shipping entries below were
only a missing `backend/.env`. With one, the full suite passes: 510 tests.

### 11 October 2026: shipping phase 3, DHL Express for international orders

International orders can now go out with **DHL Express**, booked from the
order screen. It is off until `DHL_ENABLED=true`, and points at DHL's **test
environment** by default.

**How it runs**
1. **Checkout:** `POST /rates` lists DHL's products for the destination,
   cheapest first, with the 10% buffer. Restrict them with `DHL_PRODUCTS=P`.
   - **A USD billing price** is converted at the usable FX rate.
   - **Anything else** falls back to the ₵350 rate.
   - **ETAs** are §8's bands, not DHL's.
2. **Customs data required.** With DHL on, a cart holding a product with no
   weight, packed size or HS code is **refused**: 422 with `blocked_items`,
   and the storefront names the products. It is not charged a fallback for a
   parcel nobody can send. New nullable product columns hold this data:
   - `weight_grams`, `length_mm`, `width_mm`, `height_mm`
   - `hs_code` and `origin_country` (default GH)
   - `customs_description`

   They are edited on the admin product page in a new "Shipping and customs"
   section (`products.write`), with a "Ready to ship abroad" badge.
3. **"Mark packed & book DHL Express"** does one `POST /shipments` call
   covering:
   - the AWB;
   - the label and commercial invoice, stored in the **private** bucket at
     `shipments/{uuid}/` (admin opens them through a 10-minute signed link
     from "Print label" and "Customs invoice");
   - the pickup (`pickup.isRequested`, so there is no separate pickup call);
   - **DAP** terms: §8 makes duties the customer's.

   The order goes to shipped, and the customer is told with the tracking link.
4. **Tracking:** `GET /shipments/{awb}/tracking` hourly (`DHL_POLL_MINUTES`).
   - `PU`: in transit.
   - `WC`: out for delivery.
   - `OK`: delivered.
   - `RT`: returned.
   - Any other checkpoint keeps the parcel in transit, and its description is
     recorded so a person can read it.

**No idempotency at DHL.** A booking failure is **never retried**. A timeout
may have created the shipment anyway, so it goes to the team with "check MyDHL
for order X before booking again", and an AWB is never booked twice.

**Duties estimate at checkout** (`POST /landed-cost`) is built but **off**
(`SHIPPING_DHL_LANDED_COST=false`). It is shown and never charged, but its
breakdown codes (`DUTY`/`TAX`) are the least certain part.

**Not verified against DHL's own spec.**
- **Confirmed** from DHL's developer portal: paths, base URLs and Basic auth.
- **Unconfirmed**, built to match the open-source `sonnenglas/mydhl-php-sdk`
  (spec 3.3.1), because DHL's spec only renders in a browser:
  - the request and response bodies;
  - the `x-version` header DHL requires;
  - the checkpoint codes.
- `tests/Feature/Shipping/DhlExpressCarrierTest.php` pins exactly what is sent,
  so the first run against the test API will show what needs correcting.
  Fix the driver and the fixtures together.

**Without credentials** (local development, `DHL_ENABLED=true`), a
`FakeDhlCarrier` quotes two products, writes a blank PDF label and walks
tracking to delivered. Production without credentials skips DHL.

**New env keys** (all in `backend/.env.example`):
- `DHL_ENABLED`, `DHL_API_USERNAME`, `DHL_API_PASSWORD`, `DHL_ACCOUNT_NUMBER`
- `DHL_API_VERSION`, `DHL_POLL_MINUTES`, `DHL_PRODUCTS`
- `DHL_REQUEST_PICKUP`, `DHL_PICKUP_CLOSE_TIME`, `DHL_PICKUP_LOCATION`
- `SHIPPING_DHL_LANDED_COST`, `SHIPPING_ORIGIN_POSTCODE`
- `DHL_API_KEY` is gone.

**Checked**
- **18 new tests** against `Http::fake()`.
- **Full suite passes**, apart from the 4 `AdminAuthTest` cases that need a
  `.env`.
- Driven in Chrome with the fake DHL:
  1. A London checkout was blocked for missing customs data.
  2. The customs data was filled in on the product page.
  3. The checkout then offered DHL Express Worldwide (₵410) and 12:00.
  4. Packing booked it. The label opened and the poller followed it to
     delivered.
- **Not checked against DHL's real API**, since no credentials exist.

**Before switching DHL on**
1. Get credentials from a DHL Express account consultant. Confirm the
   account's billing currency, and that **DAP** is allowed.
2. Run one rate and one shipment against `/mydhlapi/test`.
3. Enter weight, size and HS code for **every** product. While DHL is on, a
   product without them can't be ordered abroad.

### 11 October 2026: shipping phase 2, Yango for Accra

Accra-zone orders can now go out with a **Yango courier**, booked from the
order screen. It is off until `YANGO_ENABLED=true`.

**How it runs**
1. **Checkout:** prices with `check-price`, plus the 10% buffer.
2. **"Mark packed & book Yango"** (`POST /admin/shipments/{id}/pack`,
   `shipments.update`): creates the claim with `request_id = {uuid}-a{attempt}`,
   so a retry or double click can never order two couriers.
3. **The poller** (`PollActiveShipments`, every minute; each shipment has its
   own `next_poll_at`):
   - sees `ready_for_approval` and accepts the claim with its `version`, well
     inside the 10-minute offer window;
   - once a courier is assigned, fetches the tracking link, marks the order
     shipped and tells the customer once;
   - at delivery, records Yango's final price.
4. **No courier** (`performer_not_found`, or still searching after 15
   minutes):
   - cancel through `cancel-info`, then `cancel`, and try once more;
   - after that, hand over to the next carrier in the Accra chain (Swoove,
     phase 4);
   - otherwise mark it failed and tell the team.
   - **A claim Yango won't let us cancel is never re-booked**, because its
     courier may still be on the way.

**The guard.** `YangoCarrier::confirm()` refuses outside
`APP_ENV=production` before any request is built, and no setting overrides
it. `auto_accept` is never sent, and an assertion makes sure of that. There
is no Yango sandbox, so on staging with a real token claims are created and
priced, then marked failed: "only accepted in production". They lapse
unaccepted, at no cost.

**Without a token** (local development, `YANGO_ENABLED=true`), a
`FakeYangoCarrier` walks a claim through Yango's real status names, one step
per poll. Putting `NOCOURIER` in the address line exercises the retry path.
Production without a token skips Yango, and Accra falls back to manual.

**Every request and field is from the Express API reference:**
- Bearer auth and `Accept-Language: en`.
- Coordinates are `[lng, lat]`.
- Prices are `Decimal(18,4)` strings, parsed without floats.
- The spelling is `droppof_point`, as Yango spells it.
- **All 26 claim statuses are mapped**, and a test pins the list.
- **Still undocumented:** the callback payload and its signing. The poller
  does the work; a webhook would only ever queue a refresh.

**Admin**
- **Packing:** the shipment panel gets "Mark packed" for every shipment. For
  Yango it also books the courier. Packing moves the order to `processing`
  and is refused for an order in `inventory_conflict`.
- **Courier bookings:** mark delivered and mark failed are refused while the
  booking is still being arranged (server and UI), so nobody closes a booking
  that can still send a courier.

**Deploy (`docs/deploy/contabo.md` updated)**
- Run the worker with `--queue=shipping,default`, then set
  `SHIPPING_QUEUE=shipping`.
- Cron must be running, or bookings are never confirmed.
- New env keys:
  - `YANGO_ENABLED` and `YANGO_TAXI_CLASS`
  - `YANGO_CONFIRM_POLL_SECONDS`, `YANGO_POLL_SECONDS` and
    `YANGO_COURIER_TIMEOUT_MINUTES`
  - `SHIPPING_QUEUE`
- `SHIPPING_ORIGIN_LAT` and `SHIPPING_ORIGIN_LNG` must be set, or Yango can't
  quote and checkout charges the fallback.

**Checked**
- **26 new tests** against `Http::fake()`, including the guard (nothing is
  sent outside production) and the full poll-to-delivered path in
  production.
- **Full suite passes**, apart from the 4 `AdminAuthTest` cases that need a
  `.env`.
- Driven in Chrome with the fake Yango: Accra checkout charged ₵39, "Mark
  packed & book Yango" booked it, the poller confirmed it and followed it to
  delivered, and the customer page showed "Track your delivery".
- **Not checked against the real Yango API**, since no token exists. The
  first real call should be a `check-price` from staging.

### 11 October 2026: zone-based shipping, phase 1

Delivery is now priced by **zone** before the customer pays, and every paid
order gets a **shipment** that staff dispatch from the order screen. This is
phase 1 of 4 in the shipping plan: Yango comes in phase 2, DHL in phase 3 and
Swoove in phase 4. Until then **every zone is dispatched by hand**, so nothing
here can book a real courier.

**Zones.** `ZoneResolver` decides, and the client never does:
- **Accra:** a Ghana address whose map pin falls inside the Accra polygon.
- **Ghana:** the rest of Ghana, including any Ghana address with no pin.
- **International:** any other country.

The polygon is GeoJSON uploaded in admin (Settings → Delivery). **With no
polygon there is no Accra zone**, so every Ghana order is flat-rated. Point
in polygon is about 60 lines of PHP, and no package was added.

**Pricing.** `ShippingManager` replaces `DeliveryProviderFactory`. The old
`DeliveryProvider`, `YangoService` and `DhlService` are deleted.
- Each zone has a chain of drivers in `config/shipping.php`. A driver that is
  switched off is skipped, and an empty chain falls back to `manual`.
- A live quote gets the buffer (10%, rounded up to a whole cedi).
- A failed quote charges the fallback rate, so a courier outage never blocks
  payment.
- **Ghana regions:** each region's flat rate is in `shipping_zone_rates`, set
  in admin with `pricing.write`, so Staff can't change prices.
- **Unpriced regions:** a region with no active rate is charged
  `SHIPPING_FALLBACK_GHANA_GHS`, which is ₵25, today's price. This means
  deploying it changes no price until rates are entered. Set
  `SHIPPING_UNPRICED_REGIONS=refuse` once every region you deliver to has a
  rate. The customer is then sent to WhatsApp instead.
- **Fallback rates:** Accra ₵25 and international ₵350. These are the old
  static numbers.

**Shown = charged.** The checkout steps are:
1. `POST /checkout/shipping-quote` returns the options and a `quote_id`. It
   is cached for 15 minutes and tied to the cart and the address.
2. `POST /checkout/session` takes `shipping_quote_id` and
   `shipping_option_id`, and charges exactly that.
3. An expired or mismatched quote gets **409 with a fresh quote**. The
   storefront goes back to the delivery step and shows "Delivery price
   updated".

`delivery_method` (standard/express) is gone, with one option per zone
instead. A client that sends no quote id still works, and the server prices
delivery itself. Delivery pricing now runs *before* the checkout
transaction, so a live courier call can never hold stock rows locked.

**Storefront**
- The country field lists every ISO country. This fixes "Somewhere else",
  which sent `OTHER` and got a 422.
- Ghana's region is a dropdown of the 16 regions.
- New `AddressPinPicker` gives Google Places search, a draggable pin and "Use
  my current location". It needs `NUXT_PUBLIC_GOOGLE_MAPS_KEY`. Without a key,
  only the location button shows, and that still sets coordinates.
- The summary shows the real shipping figure, and the confirmation page
  shows a "Track your delivery" link.
- `/help/shipping` was rewritten to say only what §8 says (see decision 44).

**On payment.** A queued `CreateShipmentForPaidOrder` listener opens a
`pending` shipment. **It does not book a courier.** README Feature 5 says to
book on payment, but a Yango courier arrives within minutes and §21 gives up
to 48 hours to process, so booking waits for "Mark as packed" in phase 2. A
manual shipment emails and texts the team (`OPS_ALERT_EMAIL` /
`OPS_ALERT_PHONE`). With neither set, the alert is only a log warning.

**Admin**
- **Order drawer:** has a shipment panel with these actions:
  - Record dispatch: courier, tracking number and link, what we paid, notes.
  - Mark delivered and Mark failed.
  - Dispatch by hand, which rescues a failed courier booking. It opens a new
    manual shipment and keeps the failed one on record.
- **Timeline:** the panel shows the shipment's history, which is append-only
  `shipment_events`.
- **Order follows the shipment:** dispatched makes the order `shipped` and
  tells the customer once; delivered makes it `delivered` and starts the
  returns clock. Once a shipment exists, `PATCH /admin/orders` refuses
  `shipped`/`delivered`, so the two can't disagree.
- **Shipments page:** now reads the real API (it was silently on fixtures,
  because its shape never matched). It has a "Needs attention" filter for
  failed shipments and shipments pending more than 48h.
- **Settings → Delivery:** edits the regional rates, the polygon and the
  free-shipping threshold.
- **Fix:** the drawer's "Domestic/International" read a `countryCode` the API
  never sends, so every real order showed International.

**Free shipping** is now `shipping_settings.free_shipping_threshold_ghs`.
It is **off by default** and applies to Ghana and Accra when set (decision
44). The old checkout gave ₵0 above ₵1,500 with no basis in the brand
document.

**Schema** (`2026_10_11_*`, all additive):
- `shipping_settings`
- `shipping_zone_rates`, seeded with 16 inactive regions
- `shipments`, one row per booking attempt, keyed by uuid
- `shipment_events`
- `orders.shipping_zone` and `orders.shipping_option`

Shipment statuses are the first PHP backed enums in the app
(`app/Enums/ShipmentStatus`, `ShippingZone`).

**New env keys:** `SHIPPING_*`, `OPS_ALERT_*` and `ADMIN_URL` (backend), and
`NUXT_PUBLIC_GOOGLE_MAPS_KEY` / `_MAP_ID` (storefront). Each is described in
the `.env.example` files.

**Checked:**
- **Backend suite passes**, including 42 new shipping tests. The only failures
  are the 4 `AdminAuthTest` cases that need a `.env` and failed the same way
  before this change.
- Both Nuxt apps build.
- Driven in Chrome against a local API:
  1. Kumasi checkout charged the Ashanti rate.
  2. An Accra checkout, pinned via geolocation, charged ₵25.
  3. The Accra order was paid through the fake gateway. That opened a
     shipment and logged the ops email.
  4. "Record dispatch" in admin moved the order to shipped.
- **Not checked:** the Google Maps search and map, since no key exists.

**Found on the way, not fixed:** `php artisan db:seed` can't succeed
locally. `DatabaseSeeder` demands a 12+ character admin password, but the
local default is `password` (8 characters).

### 10 October 2026: Stories, Bookings, cart, checkout, account, sign-in and the header dropdown match the home page

The pages the home page redesign didn't reach now use its look: white
backgrounds, hairline rules, square corners, outlined buttons and small
tracked capitals. Only the markup and classes changed. Data, validation, copy
and routes are the same.

- **Two new classes in `assets/css/main.css`.** `.caps-title` is the product
  and story tile name (14px bold, uppercase, tracked, ink). `.caps-label` is
  the header's category-row style (12px uppercase, tracked) and is used for
  eyebrows, tabs, breadcrumbs and small labels. Please use these instead of
  writing the class strings out again. The home components still spell them
  out and were left alone.
- **Stories (`/blog`).** The heading is left-aligned. The category chips are
  now underlined text tabs on one row, which scrolls sideways on phones.
  `BlogCard` is the home page's Stories tile (4:5 photo, caps title, subtitle,
  date) in a grid with a 6px gap. The article's "Related stories" is the same
  rail as on the home page, with `HomeSectionHeading` and `CommonRailControls`.
  `BlogFeatureCard` is no longer used there, but About's `StoriesGrid` still
  uses it.
- **Bookings.** Tabs, eyebrows and "Choose a session" use `caps-label`. The
  session you pick gets an ink border and a radio dot. The off-palette
  `text-green-700` capacity text is now `text-subtle`. The form panels and
  "By appointment" cards lost their boxes and sit under hairlines instead.
  `WaitlistBanner` used the dark `chrome` and gold treatment and is now
  outlined in ink on white.
- **Cart drawer.** The title ("Your cart (n)") and the close button share one
  row above a hairline. Line items are separated by hairlines and use 3:4
  thumbnails with caps names. The footer's drop shadow is replaced by a
  hairline. "Before you go" pages with the home page's arrows, progress bar
  and count instead of dots.
- **Checkout.** Every `rounded` corner is gone. The breadcrumb, step headings
  and "Return to…" links use the caps styles. Steps you can't reach yet are
  `text-muted`; they used to be `text-line`, which was almost invisible. The
  summary has portrait thumbnails with an ink quantity badge. The discount
  "Apply" button is an outlined button, and the input is 16px so iOS doesn't
  zoom when you tap it. The tinted summary column stays as it was.
- **Account.** The `AccountShell` nav uses underlined caps tabs on phones and
  an ink left rule from `md`. On `/account`, the sign-in and create-account
  panels are two columns split by a hairline instead of two boxes. The help
  links use the home page's "Shop all" link style. Orders, settings, sign-in
  and register follow the same headings and colours.
- **Sign in and register** share a new `AccountAuthShell`
  (`components/account/AuthShell.vue`). From `lg` a tall product photo
  (`/design/about-quality.png`) sits beside the form. Above the form, two caps
  tabs switch between Sign in and Create account; they replace the "Already
  have one?" lines. Under the form there's a "No account needed" block with a
  link to shop as a guest. Below `lg` the photo is hidden so the first field
  stays above the fold. The headings are now "Welcome back" and "Create an
  account".
- **Header dropdown** (the mega menu under Best Sellers, Sandals, Ahenema and
  Sale). The panel's columns now line up with the page's 1440px measure
  instead of a `140px` inset. Column headings use `caps-label`. The two
  promos are photo-over-caption tiles like the product rail, where they used
  to be white text laid over the photo. The phone menu's accordion does the
  same on white rather than `bg-surface`. The `Closed-Toe\nShoes` line break
  in `utils/navigation.ts` was only there for the old overlaid text, so it's
  gone. `Header.vue` no longer imports `ArrowRight`.

Not checked in a browser yet. Every page renders (HTTP 200 from the dev
server), but nobody has looked at them at 375 / 768 / 1440px.

### 10 October 2026: tests run on GitHub against Postgres 18

**What changed.** A GitHub Actions workflow,
`.github/workflows/backend-tests.yml`, runs the whole backend suite twice:
once against Postgres 18, the version Neon runs in production, and once against
SQLite, which is what `php artisan test` uses on a laptop. It runs on every
push to `feat/backend` and on every PR into `dev` or `main` that touches
`backend/`. A red check means don't merge. It never touches Neon or the server.

**Two test bugs fixed so it starts green.** Both were test bugs, not app bugs
(issue 36):
- `FeedbackTest > feedback is listed newest first` passed `created_at` to
  `create()`, where it isn't fillable, so both rows got the same timestamp. It
  now time-travels back a day for the older row.
- `ProductSeederTest > each colourway has its own photographs` compared the
  key order of `colour_images`, which `jsonb` doesn't keep. Nothing reads that
  order, because the storefront looks photos up by colour name, so the test
  now compares the set of colours.

All 413 tests pass on both Postgres 18 and SQLite.

**Neon.** The production project is on Postgres 18.6, not 16. It's migrated and
seeded: 28 products and the first super admin. `docs/deploy/neon.md` and the
README now say 18. The `neondb_owner` password was reset once after being pasted
into chat, so any string copied before 10 Oct 17:10 is dead.

### 10 October 2026: no em dashes in the storefront or admin

Every em dash (`—`, plus `&mdash;`-style entities) is gone from `frontend/`
and `admin/`: about 590 in roughly 200 files. The copy that customers and staff
read was reworded by hand instead of just swapping in another symbol.

- **Page titles** use a pipe now: `Shop | Gold Coast Tokota`. The logo links'
  aria-label is "Gold Coast Tokota home".
- **Customer notices no longer mention the API.** The gift card, discount code,
  order lookup, photo upload and sign-in notices used to say things like
  "there's no discounts endpoint on the API". They now just say the feature
  isn't available online yet and offer the WhatsApp fallback.
- **WhatsApp order messages** from the cart and checkout put the variant in
  brackets after the product name, instead of after a dash.
- **Admin empty cells** show `-` instead of `—`. This covers the date
  formatters, reserved stock, customer phone, derived USD and blog publish
  dates.
- **Code comments** were repunctuated with commas, colons, semicolons or
  brackets. Nothing else changed in them.

Brand copy that comes from Figma or the brand PDF was left alone apart from
the punctuation: the About page, the news articles and the "Crafted with
Purpose" tagline. There are no behaviour changes. When you write new copy,
please don't add em dashes.

### 10 October 2026 — four checkout and install fixes from the codebase review

Found in a read-through of the whole repo. The first one blocks deploys.

- **`composer install` works on PHP 8.3 again.** Since the S3 change on 2 Oct,
  `composer.lock` had pinned Symfony 8.x components that need **PHP 8.4.1 or
  later**, and removing S3 and adding R2 kept them. Ubuntu 24.04 ships PHP 8.3,
  `docs/deploy/contabo.md` installs `php8.3-*`, and the Dockerfile is on 8.3, so
  `composer install` on the Contabo box would have refused the lock.
  `composer.json` now pins `config.platform.php` to 8.3.0. The lock moves those
  seven packages (clock, css-selector, event-dispatcher, filesystem, string,
  translation, yaml) to Symfony **7.4 LTS** and bumps two polyfills. No other
  package changed. **Run `composer update` with PHP 8.3 in mind:** the pin
  stops a newer local PHP from pulling 8.4-only versions back in.
- **A late payment no longer oversells.** Holds are one counter per stock row,
  and an expired counter is wiped whole, but Paystack's payment page stays open
  past the 15 minutes. Before this fix, a customer who paid late was finalised as
  if their hold were still there. The decrement came out of whoever had reserved
  since, and a pair already resold was sold twice. Each order now records when
  its hold lapses (`orders.reservation_expires_at`), and each stock row records
  when its counter was last wiped (`inventory_items.reservations_cleared_at`).
  A late payment is sold from the shelf if a pair is still free. If none is, the
  order is marked **`inventory_conflict`**, with nothing decremented, for a
  person to resolve (make another pair, swap the size, or refund). Watch for that
  status in the admin orders list. **New migration:** run
  `migrate --database=pgsql_direct` on deploy as usual.
- **Checkout no longer holds stock locked while Paystack answers.** The call to
  `/transaction/initialize` (up to 15s, retried twice) ran inside the
  transaction that row-locks the reserved stock, so every other checkout for the
  same size waited on it. Paystack is now called after the order and holds
  commit. If it fails, the holds are released and the order deleted, so an
  abandoned checkout still leaves nothing behind.
- **A webhook that fails partway is retried.** The "processed" marker used to be
  written before the order was updated, in a separate statement, so a failure in
  between was answered "already processed" on Paystack's retry and the payment
  was never recorded. The marker and the order change now commit together, and
  `OrderPaid` fires after the commit. This also closes half of issue 36: the
  replay test now passes on Postgres.

Tests: **413 passing** on SQLite (6 new). On a scratch Postgres 16, 411 of 413
pass; the two failures exist without this change too (issue 36).

### 10 October 2026 — new hosting: Vercel, Contabo, Neon, Cloudflare

**Render is no longer used.** `render.yaml` is deleted. The new split:

| Piece | Where | Who sets it up |
|---|---|---|
| Storefront, admin | Vercel | already deployed there |
| API, queue worker, scheduler, Redis | Contabo VPS | a colleague — `docs/deploy/contabo.md` |
| Database | Neon, Frankfurt | Edward — `docs/deploy/neon.md` |
| Uploaded images | Cloudflare R2 | whoever holds the Cloudflare account — `contabo.md` §7 |
| DNS, TLS for the API | Cloudflare | same |

**Code:**
- **Images on R2.** `league/flysystem-aws-s3-v3` is back: R2 speaks the S3
  protocol, so this is the client library only, with no AWS account. Two new
  disks: **`r2`** (public bucket, media library) and **`r2-private`** (DIY
  reference photos). An R2 bucket is public or private as a whole, so one
  bucket can't do both. `MediaStorage` gains `privateDisk()` and
  `privateUrl()`; DIY photos are shown through **15-minute signed links**.
  Locally both disks stay `public`. **This closes D3 once the buckets exist.**
- **Redis** for the queue, cache and sessions in production, via
  `predis/predis` (no PHP extension needed). Keeps the worker from polling
  Neon every 3 s, so Neon can sleep when idle. Local development still uses
  `database`.
- **Neon:** new `pgsql_direct` connection (`DB_DIRECT_URL`, falling back to
  `DB_URL`) for migrations: `php artisan migrate --force --database=pgsql_direct`.
  Checked: a `postgresql://` URL through it migrates a fresh database (37
  migrations).
- **The seeder refuses to run in production without `SEED_ADMIN_PASSWORD`**
  (12+ characters). Its development password is `password`, which would have
  been a live super_admin on a fresh production database.
- 407 tests passing (6 new: R2 disk config, private-disk routing, signed
  links, local fallback, seeder password ×2).

**Not verified yet:** Redis itself, since there's no Redis on the dev Mac.
The settings are Laravel's stock Redis drivers; the first run on the server
is the real test. Nothing has been tried against a real R2 bucket or Neon
project yet.

### 10 October 2026 — S3 image storage removed

The team is not using AWS, so the 2 Oct S3 change is undone.

- **Removed:** `league/flysystem-aws-s3-v3` (and the AWS SDK it pulled in),
  the `s3` disk, `MEDIA_DISK`, the `AWS_*` lines in `.env.example` and
  `render.yaml`, the `media:import-product-photos` command and its run on
  boot, and the 15-minute signed links for DIY photos.
- **Product photos load from the storefront again** (`frontend/public/products`).
  **Do not delete that folder** — the 2 Oct note saying to is void. Rows the
  import command rewrote to `products/…` keys need no migration:
  `MediaUrl` resolves them against `STOREFRONT_URL`, like `/products/…`.
- `App\Support\MediaStorage` stays as the single seam for uploads, now
  fixed to the `public` disk.
- 401 tests passing (7 S3/import tests removed, 2 added).

**⚠️ D3 is open again.** Admin media uploads and DIY reference photos are on
Render's disk, which every deploy wipes. Needs a decision on durable storage
(a Render persistent disk, or another provider) before anyone uploads
something they need to keep.

**For someone with AWS access:** delete the `AWS_ACCESS_KEY_ID` /
`AWS_SECRET_ACCESS_KEY` / `MEDIA_DISK` / `AWS_BUCKET` / `AWS_DEFAULT_REGION`
values from the Render dashboard (`tokota-backend` group), and the
`gold-coast-tokota-media` bucket and `gold-coast-tokota-api` IAM user in AWS,
so nothing is billed when the free credit ends.

### 9 October 2026 — footer blurb line spacing

The footer's brand blurb ("Handcrafted sandals and ahenema, made in Ghana…")
now has 24px line spacing (`leading-6`). It was 16.8px, the `text-label`
default, which read cramped at the label's wide letter-spacing. The client
asked for more air.

### 9 October 2026 — hero's Shop Now above the fold

On laptop screens the home hero's Shop Now button was below the fold:

| Screen | How far below |
|---|---|
| 1440×900 | 69px |
| 1366×768 | 176px |
| 1280×720 | 195px |

The sticky header alone is 174px there. Phones and tablets were already fine.
`components/home/HeroSection.vue` now:

- **Tighter top padding.** The headline sits closer to the header
  (`pt-10 lg:pt-12`, was 64/96px).
- **Image height capped on desktop.** It is limited to the space left in the
  first view: `lg:max-h-[max(160px,calc(100svh-540px))]`. On tall screens the
  cap does nothing. On short laptops the image shrinks, with `object-contain`
  keeping the sandals whole.

Measured with Shop Now visible and room below it at:

- desktop: 1920×1080, 1440×900, 1366×768 and 1280×720;
- tablet: 768×1024;
- phones: 414×896, 375×812, 375×667 and 320×568.

`/design/hero.png` has a band of empty white built into its top. Cropping that
out of the file would let the sandals sit larger on short screens, if the
brand has a tighter export.

### 9 October 2026 — announcement strip: black, solid white text

The client tried the top strip in white and then gold, and settled on black
(`ink`) with **solid** white type. The strip is otherwise as it was before
those trials.

- **Support-hours line.** It is solid white now, where it used to be white at
  55%.
- **Separator dots.** These are white, no longer gold.
- **WhatsApp link.** It is white with a softer underline.
- **Currency switch (`dark` tone).**
  - Active cell: white fill with ink text.
  - Inactive cell: solid white text inside a faint white outline that firms up
    on hover. It used to be white at 70%.
- **Focus ring.** The strip carries `chrome-dark` again for a white focus ring.
  The rest of the header uses the base graphite ring.

### 9 October 2026 — compact currency switch on phones

On a phone the GHS|USD switch filled the black announcement strip top to
bottom. Each cell was the 44px tap target *and* the drawn box, so it outweighed
the message beside it.

`components/common/CurrencyToggle.vue` now separates the two:

- Each button is an invisible 44×44 hit area.
- The visible control is a small segmented pill inside it: 11px type on phones,
  unchanged from `lg` up.
- The two cells meet in the middle as one pill.

The flag in the strip is a little smaller below `sm`. Tap targets still measure
44px; `scripts/check-responsive.mjs` is clean apart from the existing
`/shop/kentehene-collection` 404.

### 9 October 2026 — home page trimmed and knitted together; outlined buttons

**Home page** (`pages/index.vue`). Eight sections become four: hero, a product
rail, the sustainability banner and Stories. The client chose all four cuts:

- **Editorial pair** ("Our Holiday Gift Picks" / "Cleaner Footwear"). The copy
  was seasonal, and the second card repeated the sustainability banner.
- **Testimonial block.** It held one review crediting a product that doesn't
  exist. Open issue #16 no longer affects any live page.
- **Value props row.** "Come Say Hi" printed a street address that `/stores`
  deliberately leaves out, and the shipping line repeated the announcement bar.
- **Customer photo gallery.** Its "shop this look" cart buttons all went to
  `/shop`. **`/community/submit` is now unlinked from the home page.** It still
  resolves.

Their components and the images only they used are deleted (`ugc-*`,
`value-*`, `testimonial.png`, `editorial-cleaner-footwear.png`), along with
`CarouselArrow` and `CarouselDots`, which had no users left.
`editorial-gift-picks.png` stays because `utils/newsPosts.ts` uses it.

- **Product rail** (`components/home/FeaturedCollection.vue`), after the
  Crockett & Jones rail the client sent:
  - ten products in tall 3:4 tiles, running off the right edge;
  - the name in bold tracked capitals, with the pictured colourway
    (`product.color`) beneath it;
  - a "Shop all" link instead of the "Shop Your Favorites" button.
- **Stories** uses the same rail, so the two read as one system.
- **New `CommonRailControls`**: arrows, a progress bar that tracks the visible
  window, and an `n/N` count. It reads N/N once the rail reaches its end, since
  the last cards can never reach the left edge. `useScrollRail` now also returns
  `activeSlide`, `slideCount` and `thumb`.
- **New `HomeSectionHeading`**: title on the left, tracked uppercase link on the
  right. It is the one heading treatment for both rails.
- **Sustainability banner** no longer promises "our latest Impact Report", which
  was removed from the site earlier.
- With the API down the product rail renders only its heading, by design (no
  fake products).

**Buttons, site-wide.** At the client's request every call-to-action is white
with a thin black outline at rest and fills black on hover or keyboard focus.
The look is one class pair in `assets/css/main.css`:

- `.btn-outline` for buttons on light grounds.
- `.btn-outline-on-dark`, whose outline turns white when filled so it keeps an
  edge on photography or black. It is used by the sustainability banner and the
  About band, whose WhatsApp button was gold.

It is applied in four places:

- `CommonBrandButton`: all variants; the variant names are kept so call sites
  didn't change.
- `CommonWhatsAppLink`: `outlined`, `solid` and `gold`.
- The light newsletter form's submit.
- The cart drawer's "Add".

Disabled buttons never fill. Selection states (chosen size, active filter,
currency toggle) are toggles rather than buttons, and stay filled.

Checked against the dev server with the API running:

- screenshots at 1440 and 375;
- the rail arrows and counter, including disabled arrows at both ends;
- rest and hover button states;
- `scripts/check-responsive.mjs`, which found no overflow or tap-target issues
  (the only finding is the existing `/shop/kentehene-collection` 404).

### 9 October 2026 — white header and footer

The header and footer leave the dark `chrome` ground from Template B. The client
asked for white with black accents and supplied the Crockett & Jones header as
the reference.

- **Header** (`components/layout/Header.vue`). Logo row and category row are
  white, each with a `line` hairline under it. The dark logo (`/brand/logo.png`)
  replaces the white one and is a little larger. Labels are uppercase and
  tracked. The current primary tab is marked by a 1px black rule instead of
  the gold bar. Category items with a mega menu get a caret that flips while
  the menu is open. The open or current item goes full ink and is underlined.
  The cart sits in a grey circle, as in the reference, and its count badge is
  black. The mobile drawer is white too.
- **Kept black:** the announcement strip at the very top (`ink`), with the
  flag and the GHS|USD switch. It is the one solid black band. Making it white
  as well is a one-class change if the client wants that.
- **Sale** in the category row uses plain `sale` red now, which clears 4.5:1 on
  white. `sale-on-dark` remains only for the dark newsletter form's error line.
- **Footer** (`components/layout/Footer.vue`). White, with a hairline on top so
  it doesn't merge into white sections above it. Headings are bold black, links
  are graphite and turn ink on hover, and the newsletter uses the light form.
  `NewsletterForm` takes an optional `placeholder`, because the light default
  ("Sign up for our Newsletter here!") was cut off in the footer column.
- `.chrome-dark` (white focus ring) is now only on the announcement strip.
  Everything else uses the base graphite ring.
- Checked with `scripts/check-responsive.mjs` against the dev server: no
  overflow or tap-target findings on any route. The only errors were 404s for
  `/shop/kentehene-collection`, which isn't in the local database.

### 9 October 2026 — product details as an accordion

Below Add to Cart, the product page's buy panel stacked three service promises
with icons, the description, Model, Fit and Sustainability, all open. It is now
one accordion, following two reference screenshots from the client: Description,
Materials & Care, Fit, Shipping & Returns, Sustainability.

- **New `components/common/AccordionItem.vue`.** It animates in CSS only: the
  panel is a one-row grid going from `0fr` to `1fr`, which transitions smoothly
  where `height: auto` can't. No JS measuring, it works in the SSR HTML, and the
  content stays in the DOM for search engines. A closed panel turns
  `visibility: hidden` after it collapses, so its links leave the Tab order. The
  trigger has `aria-expanded` and `aria-controls`, and the panel is a labelled
  region. Reduced motion turns the animation off. All sections start closed.
- **Description:** `description_heading` and `description` when set. **No
  product has a description yet**, so until the admin fills them in it shows
  the brand line from GOLD_COAST_TOKOTA.md §6.
- **Materials & Care:** the product's `materials` as chips (every product has
  them), the §8 handmade-variation note, and a WhatsApp link for care
  questions. **The doc has no care instructions**, so none were written; see
  decision 45.
- **Fit:** `model_note` when set, "Sizes are EU" plus the size guide's
  between-sizes line, and links to the size guide modal and Contact.
- **Shipping & Returns:** only what §8, §9 and §21 state (48h processing, Ghana
  1–2 business days, international 5–21 by region with duties on the customer,
  7-day returns for defective, damaged or incorrect pairs, size exchange subject
  to stock, custom and sale items not returnable), plus links to `/help/shipping`
  and `/help/returns`.
- **Sustainability:** the §7 brand line plus the certification image.
- **Removed: the three service promises, and `components/shop/BenefitIcon.vue`
  (now unused).** They didn't match the business doc, which §22 doesn't allow;
  see decision 44.

Checked in headless Chrome at 1280px on Agudie. Opening Shipping & Returns grows
its height over about 300ms (0 → 63 → 160 → 203 → 206px), and closing mirrors it
and ends `visibility: hidden`. With every section closed, 0 of the 5 links
inside can take focus; an open section's links can. The whole panel now sits
beside the photo at desktop height.

### 9 October 2026 — size guide opens as a modal on the product page

Both "Size Guide" links on the product page (beside the sizes, and under Fit)
used to navigate to `/size-guide`, losing the shopper's colour, size and scroll
position. They now open the guide in a modal with a close button top right.
The links keep `href="/size-guide"`, so a modified click (new tab or window)
and no-JavaScript visits still reach the page.

- **`components/common/Modal.vue` reworked.** Nothing used it before. Changes:
  close button top right (`PhX`); a `size="lg"` variant (960px); teleported to
  `<body>` (the buy panel is `sticky`, which creates a stacking context a modal
  inside it can't escape); Tab kept inside the dialog; only the body scrolls, so
  the title and × stay put; an optional full-bleed `#footer` slot. It already
  had scroll lock, Escape and focus return.
- **New `components/shop/SizeGuideModal.vue`:** chart first, then how to
  measure, then a black "Still unsure?" strip with WhatsApp and a link to the
  full page. Layout follows the reference screenshot the client shared.
- **Size guide content moved to `utils/sizeGuide.ts`** (rows, steps, the
  between-sizes line), and the table to `components/shop/SizeChart.vue`. The
  page and the modal both use them, so they can't disagree. The old NOTE moved
  with the data: **the conversions are the standard ladder, not measured
  Gold Coast Tokota lasts. Confirm before launch.**
- **The table no longer has a 420px minimum width.** Cell padding is 10px below
  `sm` and measurements don't wrap, so all four columns fit a 320px phone. In the
  modal the minimum had hidden the US column behind a sideways scroll.

Checked in headless Chrome on Agudie's page, driven through DevTools:
- Clicking the link opens the dialog on `<body>`; the URL stays
  `/shop/agudie`.
- The page behind is scroll-locked, and unlocked after closing.
- The ×, Escape and a backdrop click each close it and return focus to the
  link.
- Tab wraps from the last link to × and back.
- At 1280px it renders as in the reference. At 390px and 320px (device
  emulation) the dialog fits and the table needs no sideways scroll.
- `/size-guide` still renders (200) with the shared table and steps.

**Follow-up the same day (client feedback):**
- **Shorter:** the `lg` modal is capped at 640px tall (it used to fill the
  screen) and its body scrolls past that. The modal uses a new `dense` option on
  `ShopSizeChart` (shorter rows, smaller figures). Header padding is tighter.
- **The footer rendered "See thefull size guide."** Vue drops the whitespace
  between a `<template v-if>` and the link after it, which happened in the
  branch shown when no WhatsApp number is configured. It is now a line of text
  ("Still unsure? We'll help you pick a size.") plus separate, spaced links (ASK
  ON WHATSAPP, FULL SIZE GUIDE), stacking under the text on a phone. With no
  number it reads "Still unsure? The full guide has more detail." with just the
  page link.
- **No em dashes in the size guide's visible text** (`utils/sizeGuide.ts` and
  `pages/size-guide.vue` body copy). The browser-tab title "Size guide — Gold
  Coast Tokota" keeps the dash because every page's title uses that pattern.
- **How-to-measure steps in the modal are body size (16px)**, as on the page.
- **Table headings match the figures under them** (14px in the modal, 16px on
  the page; they used to be 12px). Headings may now wrap: "Foot length" takes
  two lines on a 320px phone, so the table still needs no sideways scroll.
  Checked at 320px in the modal and on the page.

Checked at 1280×900 and 390×844: the modal is 640px tall, its visible text has
no em dashes, and the footer reads correctly.

### 9 October 2026 — sizes hint that they scroll

On the product page, when the size row overflows, it now slides to its end and
back once, so it's clear there are more sizes off to the side.
`ShopSizeSelector` gains a `hint` prop. Only `ProductPurchasePanel` sets it:
a shop grid of cards all sliding at once would be noise, but a card can opt in.

- Plays **once**, the first time the row is at least 60% on screen
  (IntersectionObserver). On a phone the panel is below the gallery, so playing
  on mount would happen out of sight.
- Only if the row actually overflows, and **not under
  `prefers-reduced-motion`**.
- **Stops the moment the visitor interacts**: pointerdown, wheel, touchstart,
  keydown or focus inside the row. It never fights the visitor's own scroll.
- GSAP (lazy-imported, client-only like the other motion components) animates
  a plain number copied to `scrollLeft`, so no ScrollTo plugin is needed.
  Timing: 0.4s delay, 0.9s out, 0.35s pause, 0.9s back, `power2.inOut`.

Checked in headless Chrome at 1280px on Agudie (10 sizes, 92px of overflow),
sampling `scrollLeft` every 100ms. It goes 0 → 92, holds, and eases back to 0.
Under reduced motion it stays at 0. A pointerdown midway stops it where it is.

### 9 October 2026 — product page buy panel no longer cut off

On the product page, the buy panel's left edge was clipped: the first letter of
"Men", "Color" and the product name, and half the selected colour swatch.

**Cause.** From `md` the panel (`ProductPurchasePanel.vue`) is sticky with its
own vertical scroll, and a scroll container clips on both axes. The colour row
(`-m-1.5`) and size row (`-m-1`) deliberately stick out a few pixels so their
44px tap areas line up with the text. On the left that clipped the swatch's
ring. On the right it gave the panel a few pixels of sideways scroll, so a
trackpad swipe or tabbing to a size shifted the whole panel left. The size row's
one-line scroll from earlier today made this easier to trigger, but the overflow
was already there.

**Fix.** From `md` the panel has 12px of padding each side (`md:px-3`), offset by
`md:-mx-3`, and widths are 24px wider (364/424/464). So the content is still
340/400/440px wide and sits exactly where it did. `md:overflow-x-hidden` blocks
sideways scrolling.

Checked in headless Chrome at 1280px on Agudie's page: the panel's scrollWidth
equals its clientWidth (464). Setting `scrollLeft` leaves it at 0. Focusing the
10th, off-screen size scrolls only the size row (92px), not the panel. Name,
first swatch and first size all start at the same x (724), and the swatch's ring
is fully visible.

### 9 October 2026 — sizes scroll in one row; shop cards line up

`components/shop/SizeSelector.vue`, shared by the shop-grid card and the
product page, used to wrap. A product with many sizes (Agudie and Ohene have 10)
grew a second row, and its card no longer lined up with its neighbours.

- The sizes are now **one row that scrolls sideways** and never wraps.
- **The scrollbar is hidden**, because it would add height only to the cards
  that overflow and break the alignment again. Instead, a 24px fade (a CSS mask)
  appears on whichever edge has more sizes past it. It is measured after mount
  with a `ResizeObserver`, so the server render has no fade.
- Scrollable by touch, trackpad, Shift + mouse wheel, and Tab. A mouse with only
  a vertical wheel and no Shift can't reach the hidden sizes; arrow buttons would
  be the next step if that matters.

Checked with headless Chrome screenshots at 1440px (shop grid and Ohene's
product page). Agudie's 10 sizes sit in one faded row, level with the cards
beside it. Phone width could only be checked at about 500px (headless Chrome
won't go narrower): there, every card's sizes went from two rows to one.

### 8 October 2026 — browser console errors

**Icon warnings: Vue bumped 3.5.39 → 3.5.43** (`frontend/package-lock.json`
only; `package.json`'s `^3.5.13` already allowed it). Every Phosphor icon
logged `Failed setting prop "width" on <svg> … Attempted to assign to readonly
property` during hydration. Vue 3.5.39 re-applied an element's dynamic props
while hydrating but passed no namespace, so it treated `<svg width>` as an HTML
property and tried `svg.width = 20`, which is read-only. Vue 3.5.43 passes the
namespace and skips attributes that already match. Nothing in our code changed.
The lockfile also moved Vue's own compiler dependencies (`@babel/parser`,
`@babel/types`, `postcss`, `nanoid`, `source-map-js`), all patch releases.
**Restart the dev server after pulling** so Vite re-bundles Vue.

**`fx-rate` "Could not connect to the server":** the backend wasn't running.
That error disappears when it is. It appeared twice because ofetch retries a
failed GET once by default. `loadFxRate()` now passes `retry: 0`, since choosing
USD already retries.

### 8 October 2026 — homepage featured row is real products only

The "Locally Made, Top Quality" row above **Shop Your Favorites**
(`components/home/FeaturedCollection.vue`) used to fall back to five tiles from
the Figma design (Adehye, Sikapa, Obrempong, Kentehene, Osagyefo) whenever the
API returned nothing, e.g. whenever the backend wasn't running locally. **None of
those is a real product, so each tile linked to a 404.**

- The design fallback is gone, along with its five images
  (`public/design/cat-*.png`, used nowhere else). If the API fails, the row is
  left out and the button to `/shop` remains.
- `pages/index.vue` asks for `GET /products?per_page=5` instead of
  `?featured=true`. The catalogue's default order is featured first, then
  newest, so this gives the featured products, topped up with the newest when
  fewer than five are flagged. Five are flagged today: Abrantie, Domfo, Obaapa,
  Odeneho, Osram. ⚠️ **The admin can't change that yet:** the product page shows
  a "Featured" badge but has no control for it, though `PUT
  /admin/products/{id}` already accepts `is_featured`. Until a control is added,
  changing the homepage row means a database edit.
- A product with no photo shows a plain frame instead of borrowing a design
  image.

Checked: with the API up the homepage renders those five, linking to their pages
with their own photos. With it down the page renders (200) with the button and
no tiles.

### 8 October 2026 — the GHS|USD switch changes the prices

The conversion maths was fine: with the API up, a USD visitor gets USD prices.
The problem was what happened when the rate didn't load:

- `plugins/fx-rate.ts` fetched the rate once, during the server render, through
  `useAsyncData`. If that fetch failed (API down, slow or 503), the browser
  reused the failed result and never asked again. The rate stayed 0, and
  `PriceDisplay` correctly fell back to cedis for the whole visit.
- The switch still highlighted USD, so clicking it looked like it did nothing.

Fixes:
- **`stores/currency.ts` gains `loadFxRate()`.** The plugin awaits it during the
  server render, so a USD visitor still gets USD in the first paint. Pinia passes
  the rate to the browser. If the server's attempt failed, the browser tries
  again without blocking the page.
- **Choosing USD with no rate loaded fetches one** (`setCurrency`).
- **`CurrencyToggle` highlights the currency prices are actually shown in**
  (`displayCurrency`), not the last one clicked. It moves to USD when the prices
  do.

Checked: the server render gives USD prices with a USD cookie (shop and product
page) and cedis without one; with the API down a page still renders (200), in
cedis. The browser retry and clicking the switch were **not** tested in a real
browser.

Still open: the only rate in the local database is the seeded `0.075`
(`source: seed-placeholder`). `RefreshFxRate` is scheduled hourly
(`routes/console.php`), so real rates need the scheduler running and an
exchangerate.host key set.

### 8 October 2026 — product gallery no longer changes photo on hover

On the product detail page, hovering the main image swapped it for the next
photo in the set and swapped back on mouse-out. It came from the Template B
mockup but read as a bug — the photo changed under the cursor without the
customer asking. Removed from `components/shop/ProductGallery.vue`: the main
frame now shows the thumbnail that is selected, and only a click on the rail
changes it. The shop grid's card cross-fade (`ProductCard.vue`) is a separate
feature and is unchanged.

### 2 October 2026 — images move to S3 (issue D3) — *undone 10 Oct*

Render's disk is wiped on every deploy, so admin media uploads and customers'
DIY reference photos would have vanished at each release. The product photos
had been committed to the storefront to sidestep that. Production now uses an
**S3 bucket**; local development keeps using the local disk.

**AWS (set up on 2 Oct):**
- Bucket **`gold-coast-tokota-media`** in **`eu-north-1` (Stockholm)**. London
  needs the account's "advanced features", which weren't activated.
- **Versioning is on.**
- The bucket policy makes **only `products/` and `media/`** publicly readable.
  `booking-references/` (DIY photos) and everything else is private.
- The app uses an IAM user, `gold-coast-tokota-api`, limited to this bucket
  (`GoldCoastTokotaMediaAccess`).
- ⚠️ **The account is on AWS's free plan: $100 credit, 183 days from 2 Oct.**
  Upgrade to the paid plan before about late March 2027, or access ends and
  every product photo stops loading. Usage costs cents a month.
- ⚠️ **MFA on the account is not yet set up.**

**Code:**
- **`MEDIA_DISK`** (`public` default, `s3` in production) picks the disk.
  `App\Support\MediaStorage` is the only code that reads it. Media uploads,
  DIY uploads, the prune job and booking photo links all go through it.
- **DIY photos in the admin are signed links that expire after 15 minutes**
  on S3. A copied link stops working instead of exposing a customer's photo.
- **Product photos are stored as keys** (`products/domfo/1-tan.webp`), and
  the API resolves them to absolute URLs. **`images` and `colour_images` on
  `/products` are now absolute URLs**; the storefront needed no change.
- **`php artisan media:import-product-photos`** copies
  `frontend/public/products/**` to the image disk, then repoints only the
  rows whose file now exists. A failed upload never leaves broken images.
  Idempotent; `--dry-run` is available.
- **The API runs it on every boot** (Dockerfile). The container has no
  `frontend/`, so there it only repoints at photos already in the bucket.
- The S3 disk now throws on failure, so a failed upload is an error, not a
  `false` saved as an image path.
- Added `league/flysystem-aws-s3-v3`. `render.yaml` sets `MEDIA_DISK=s3`,
  the bucket and the region; **the key pair must be entered in the Render
  dashboard** (`AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` on the
  `tokota-backend` group).
- 7 new tests. **406 passing.**

**Already done:** all 63 product photos are in the bucket (verified public,
`image/webp`). Locally they're in `storage/app/public/products`, and the local
database points at the keys. Checked in a browser: every product photo loads
on the shop, the product page and the admin. On S3: a signed private link
returns 200, the same file's plain URL 403.

**For teammates after pulling:** run `composer install`, then
`php artisan media:import-product-photos` (needs `php artisan storage:link`).

**Still to do:**
- **Delete `frontend/public/products/`** once production serves from S3. The
  design-catalogue fallback still points there.
- **Photo uploads in the admin product editor** are now possible (it's
  view-only today).
- 3 pre-existing Composer advisories (`laravel/framework`,
  `league/commonmark`) want a `composer update`. They are unrelated to S3.

### 2 October 2026 — the admin can see product photos

The admin showed no product photos anywhere: no thumbnail in the products
list, no photo section in the editor. Showing them wasn't a one-liner, because
`products.images` holds storefront-relative paths (`/products/domfo/1-tan.webp`).
Loaded from the admin's origin, that path returns the admin's own HTML page.

- **`App\Support\MediaUrl::absolute()`** resolves a stored reference into a URL
  any app can load:
  - absolute URLs are kept
  - `/…` paths resolve against `STOREFRONT_URL`
  - bare storage paths go through the `public` disk

  When images move to object storage (D3), this class is the only thing that
  needs to learn the bucket's address.
- **`AdminProductResource`** adds `image_urls` and `colour_photos`
  (`[{colour, hex, urls}]`, swatch order). `images` stays raw so a save
  round-trips what is stored.
- **Admin:** a thumbnail in the products list, and a **Photos** section in the
  product editor grouped by colourway, flagging any colour with no photo.
  **View-only on purpose:** uploads would land on Render's disk, which every
  deploy wipes. Editing photos arrives with object storage.
- The **Media** page stays empty. It only lists files uploaded through the
  admin, and the 63 product photos were committed to the storefront instead.
- 2 new tests. **399 passing.** Verified in a browser: list thumbnails load,
  and Nshira shows "Brown · 1 photo, Black · 2 photos".

### 2 October 2026 — recommendations come from the database

"Recommended Products" on the product page and "Before You Go" in the cart
drawer both read a hardcoded copy of the catalogue (`utils/designCatalogue.ts`).
A deactivated, repriced or sold-out style kept being recommended.

- **`GET /products/recommendations?for=…&limit=4`** ranks active products:
  - shares a department with a `for` product (women's styles for a women's
    style)
  - then same category
  - then in stock
  - then featured
  - name breaks ties, so the server render and the browser agree

  `for` products are excluded. Sold-out styles only fill empty slots, so the
  row isn't blank in production before stock is entered.
- **Product page:** fetched during the server render with the product
  (`for` = the product).
- **Cart drawer:** fetched when the drawer opens or the cart's products change
  (`for` = everything in the cart), so it never suggests what's already in the
  cart.
- Both fall back to the design catalogue only if the API can't be reached,
  the same as the product page itself.
- 7 new tests. **397 passing.** Verified in a browser: with Asantewaa
  deactivated it dropped out of both places, and Ohene took its slot.

### 2 October 2026 — colour is a stock axis (issue 39)

Each photo shows a different colourway of a style, but stock was tracked by
size alone. A customer couldn't say which colour they wanted, and the shop
couldn't know which pair to send: the first real test order read just "42".

- **Stock rows are colour × size.** `variant_attributes` is now
  `{size, colour}`. Migration `2026_10_02_090000` assigns every existing
  size-only row to the product's primary colour (`products.color`) and
  deletes nothing, so entered counts and past orders keep pointing at real
  rows. The seeder then adds the other colours across the size range: **0 in
  production**, 5 locally.
- **Assumption, reversible:** the sheets give one size range per style, so
  every colour is seeded in every size. A colour that isn't made in some size
  just stays at 0 in admin.
- **`colour_images`** (new column, also in `products.json`) maps each colour to
  its photos, derived from the `<n>-<colour>.webp` filenames. All 28 styles
  were checked: every colour has a photo and every photo's colour is listed.
  It lives in its own column because the colour filter substring-searches
  `colors`, and image paths there would make "tan" match
  `/products/asan`**`ta`**`ewaa/…`.
- **API:** `variant_availability` (`{colour: {size: n}}`) on the product and
  stock endpoints; `size_availability` is still the all-colours sum.
- **Checkout** takes `colour` per line, case-insensitive. It's required when
  a size comes in several colours, and refused if the style isn't made in
  that colour. Order lines read `"42 | Tan"`.
- **Storefront:**
  - The product page gallery shows only the chosen colour's photos (picked on
    the page, so the server render matches).
  - Sizes are struck through per colour.
  - A colourway with nothing left gets a struck-through swatch.
  - The card's quick-add checks the pictured colour's stock.
  - Checkout sends the colour from the cart line.
- **Admin:** the inventory list already shows every variant attribute, so
  rows read "size 42 · colour Tan" with no change; stock is entered per
  colour. 12 new tests. **390 passing.**

Verified in a browser on local Postgres: the gallery swapped to the Blue photo,
Blue 43 (zeroed) was struck through for Blue only, Green (zeroed) showed out
of stock, and the order line read "Domfo Collection 42 | Blue". Stock came off
the Blue 42 row, not Tan.

**Locally run `php artisan migrate && php artisan db:seed --class=ProductSeeder`**
to pick this up. To see production-like behaviour locally, run all three of
`php artisan serve`, `php artisan queue:work` (stock finalising, emails) and
`php artisan schedule:work` (releases abandoned 15-minute holds).

**Still open:**
- **Domfo's women's version (issue 40)** — per-variant pricing is now
  possible, but needs the client's size range and a decision.
- **The admin product editor can't add a new colourway yet.** New colours need
  a seed-data change for now.

### 1 October 2026 — checkout works, and so do the storefront's forms

**A customer can now buy something.** Cart → details → shipping → payment →
gateway → confirmation runs end to end. Verified in a real browser against
Postgres: the order was created, stock reserved, then finalised once paid, and
the confirmation email went out.

**Every storefront form had been failing in real browsers.** Newsletter,
feedback, both booking forms, and now checkout all used bare `$fetch`. The
storefront's origin is a Sanctum stateful domain, so a browser POST from it
needs the CSRF handshake, and without it every one was a **419**. The API tests
never caught it because test requests carry no `Origin` header.
**`frontend/composables/useApi.ts`** does the handshake (`GET /sanctum/csrf-cookie`,
then `X-XSRF-TOKEN`) with credentials included. All five forms use it now.
**Use it for any new storefront write**; customer sign-in will need it too.

**Storefront:**

- **`PaymentStep.placeOrder()` is real.** It posts the cart and redirects to
  `authorization_url` for both currencies. Errors name the cart line at fault:
  sold out (409), size not made (422), payment unavailable (503), network. The
  Stripe wording is gone.
- **Order confirmation tells the truth about payment.** It used to say "Thank
  you — your order is in · We've emailed your confirmation" for any order,
  paid or not. Now:
  - while polling: "Confirming your payment…"
  - if polling ends unpaid: "Your payment didn't go through"
  - only once paid: the thank-you
- **The cart empties only once the order reads paid**, so someone who backs out
  of Paystack keeps their basket.
- The stale "endpoint hasn't been built" copy is gone from both pages.

**Backend:**

- **Checkout lines can be `{slug, size}`** as well as `{inventory_item_id}`.
  The cart had never held real stock-row ids; it keys lines `slug:size:colour`.
  Resolving on the server also keeps carts already in customers' cookies
  working, and extends to `{slug, size, colour}` when colour variants arrive
  (issue 39). A 409 now carries `line`, the cart index at fault.
- **Fake gateway completes locally.** Its URL, `/fake-gateway/{ref}`, had no
  route, so local checkout ended on a 404. `Dev\FakeGatewayController` marks
  the order paid, fires `OrderPaid` and redirects to the confirmation page;
  `?outcome=cancel` doesn't pay. **Never registered in production.**
- **Production without a Paystack key refuses checkout (503).** Before, it
  handed out the fake gateway's URL, so a customer would type everything in
  and land on a 404. Now nothing is reserved and nothing is created.
- 7 new tests. **382 passing.**

**Locally, `OrderPaid`'s work is queued**: stock finalising and the email
wait in `jobs` until you run `php artisan queue:work`. Production runs a
worker (`render.yaml`).

### 1 October 2026 — the admin dashboard signs in, and reads the real API

**The headline: the admin app had never once shown live data.** The API side
of admin login has existed since August, but the admin app's `login()` still
threw "not built yet", the app booted on a fake demo session, and
`adminFetch` fell back to fixtures on *any* error, including the 401 every
unauthenticated call got. So all 25 built admin endpoints were bypassed and
every screen showed invented numbers. Nobody could enter stock either (issue
43), and since production seeds every size at 0, nothing could be sold.

**Admin app (`admin/`):**

- **Real sign-in.** `useAuth().login()` → `GET /sanctum/csrf-cookie` →
  `POST /admin/login`; `restoreSession()` → `GET /admin/me` on boot;
  `logout()` → `POST /admin/logout`. New `middleware/auth.global.ts` sends
  signed-out visits to `/login?redirect=…`, with same-app paths only, so
  `?redirect=//evil.example` goes to `/`. The demo session survives only in
  `NUXT_PUBLIC_ADMIN_DATA=fixtures` mode, for offline review.
- **`adminFetch` sends `X-XSRF-TOKEN`** on writes, re-read from the cookie
  each time because Laravel rotates it at login. Without it every write was a
  419.
- **401/419 now redirects to `/login`** instead of quietly showing fixtures.
- **Writes never fall back to fixtures.** Before, a failed PATCH in `auto`
  mode swallowed the API's 422 and could look as if it had saved.
- **Inventory "Adjust" works** (issue 43): `components/inventory/AdjustModal.vue`.
  The page now asks for `per_page=500`, because a fixed 50 rows showed under a
  third of the real catalogue's ~170 size rows.
- **Three crashes that only live data could expose:**
  - `/` and `/analytics` crashed on the traffic charts. The API sends those
    as `null` on purpose (no analytics yet, Feature 11); they now render
    "Not measured yet".
  - `/blog` crashed because admin blog endpoints returned the storefront
    shape. See below.
  - `MetricCard`/`DropdownItem` used `resolveComponent('NuxtLink')` in the
    template, which renders an inert `<nuxtlink>`, so dashboard tiles looked
    clickable and went nowhere.

**Backend:**

- **`AdminBlogPostResource`**, the same move products got on 8 Sep. It adds
  `author_name`, `is_published`, `updated_at`, and three new nullable columns
  the post editor already has fields for: `excerpt`, `cover_image_alt`,
  `meta_description` (migration `2026_10_01_090000`).
- **`GET /admin/inventory?per_page=`**, default 50, max 500.
- **`GET /categories` lists only categories with an active product.** Seeding
  never deletes, so any database seeded before 30 Sep, production included,
  still lists the demo-era Sandals and Ahenema categories, which link to
  empty pages.
- **`POST /admin/login` honours `remember`.** The "Keep me signed in" box was
  being ignored.
- 7 new tests. **375 passing.**

**Verified in a real browser**, not just the test suite: a Playwright run
against `php artisan serve` + Postgres + `nuxt dev` covered:

- signed-out redirect
- bad password showing Laravel's message
- login landing on the `redirect` target
- all 17 sidebar screens loading live data with no page errors
- a stock adjustment saving
- session surviving a reload
- sign-out re-locking the app

The dashboard keeps its "Demo data" chip, correctly: `/admin/activity` is
still one of the five undecided endpoints.

**Local databases are probably behind.** Mine had 8 pending migrations and was
still serving the six demo products plus seven faker ones. Run
`php artisan migrate && php artisan db:seed`. The stale products are not
deleted by the seeder; deactivate them, or `migrate:fresh --seed` if you have
nothing to keep.

⚠️ **The post editor's Publish button still has no handler**, so blog posts
can be listed but not yet written from admin. The API side is complete.

### 30 September 2026 — the real catalogue replaces the six demo products

The client sent two Drive folders, "Slippers" (26 styles) and "Shoe" (2). Each
style has its photographs and a sheet giving price, size range, materials and
gender. Those 28 are now the catalogue; the six products the storefront was
mocked up with are gone from both the API seed and the storefront fallback.

- **`backend/database/data/products.json`** (renamed from `design-products.json`)
  holds the 28. Names, prices, sizes, materials and departments are transcribed
  from the client's sheets. Prices are the sheet's cedi figure × 100 — 500 on
  the sheet is `50000` pesewas.
- **63 photographs in `frontend/public/products/<slug>/`**, resized from
  3024×4032 iPhone JPEGs (~1.5 MB each) to 1200×1600 WebP — 2.3 MB for the lot.
  Committed to the storefront rather than uploaded through the media library
  because uploads sit on Render's container-local disk and do not survive a
  redeploy (issue D3). Filenames are `<n>-<colour>.webp`.
- **New `products.materials` column** (jsonb list), emitted by `ProductResource`
  and added to `ApiProduct`. **Nothing renders it yet** — that is a storefront
  job. It is not in `tags` because tags are card badges.
- **`ProductSeeder` no longer overwrites stock.** It used to reset every size to
  the fixture's number on each run; it now creates missing sizes and leaves
  existing quantities alone.
- **`DatabaseSeeder` no longer pads the catalogue with faker products** or
  creates the Sikapa / Obrempong / Slides collections and the Sandals / Ahenema
  categories. Categories are now `slippers` and `shoes`, the client's own split.
- **`frontend/utils/designCatalogue.ts` is the same 28**, generated from the
  same data. The cart drawer and the detail page's related row read that file
  directly, so leaving the demo six there would have recommended products that
  do not exist. `SIZE_GROUPS` gained 36 and 37 — the women's styles start at 36.
- **`ProductFactory` draws its images from the real photographs.**
- **`PATCH /admin/inventory/{id}` — stock can now actually be set.** The brand
  said counts will be entered from admin, and there was no endpoint to do it:
  `inventory.adjust` existed as a capability and as an "Adjust" button, with
  nothing behind either. Takes an absolute `quantity_available` and/or
  `low_stock_threshold`; refuses a count below what pending checkouts hold;
  never touches `quantity_reserved`. Staff and up. **The admin "Adjust" button
  in `admin/pages/inventory.vue` still has no click handler** — issue 43.
- 10 new tests (`ProductSeederTest`, plus five on the adjust endpoint), including one asserting every seeded image
  path exists under `frontend/public`. **368 passing.**

**An existing database keeps the six demo rows** — the seeder upserts by slug
and deletes nothing. Locally, `php artisan migrate:fresh --seed`. Anywhere with
real orders, deactivate them from admin instead.

**Confirmed by the client the same day:** prices are in cedis; "Bona", "Macro"
and the rest are materials and are stored exactly as written; stock counts will
be set from admin; basic colour names inferred from the photos are fine.

**Judgment calls, all reversible (issues 38–43):**

- **Stock is entered by the brand from admin, not seeded.** The sheets give no
  quantities. Production seeds every size at 0; local and test databases get 5
  per size (`DEV_STOCK_PER_SIZE`) purely so checkout can be exercised.
- **No descriptions, no was-prices, no cost breakdown.** None were supplied and
  none were written. The detail page hides those sections.
- **Colour names are basic colours read off the photographs** — Black, Brown,
  Tan, Blue, Navy, Green, Red, White, Purple — which the client agreed to on
  30 Sep. Two-tone pairs take their dominant colour. Each photo is a different colourway, not a different angle — so the card's
  hover cross-fade and the gallery currently move between colours.
- **Domfo is seeded as a men's product at GHS 500.** The sheet says unisex,
  "500 for male / 300 female", sizes 40–45. One product carries one price, and
  no women's size range was given, so the women's version is not seeded.
- **Opanyin has two photos, not three.** `IMG_4416` is left out: its clasp looks
  like another brand's interlocking-letter logo.
- **The five `is_featured` products are an arbitrary spread** (Abrantie, Domfo,
  Obaapa, Odeneho, Osram) so the home page has real tiles.
- **Krakye** is spelt as the folder has it; its sheet says "Kyrakye".

### 8 September 2026 — password reset, and DIY photos stop travelling by WhatsApp

Two smaller gaps closed, both of which had a built frontend waiting on them.

**Customer password reset.** `POST /forgot-password` and `POST /reset-password`
on the `web` guard. The groundwork was already done — `passwords.customers` was
wired to `password_reset_tokens` and `Customer` was a proper `Authenticatable`
— so this is the flow, not the plumbing.

- **`/forgot-password` answers identically whether or not the address has an
  account**, and validates format only. `exists:customers,email` would have
  been the obvious rule and would have leaked the same thing through a 422:
  either turns the endpoint into a way to test which of a list of addresses
  shops here.
- Throttled 6/min per IP on top of the broker's own per-email throttle. The
  endpoint sends mail to an address the *caller* chooses, so an unthrottled one
  is a way to use this API to spam a third party.
- A reset rotates `remember_token`, so "remember me" cookies issued before it
  stop working — somebody resetting a password may be doing it *because* an old
  session is not theirs.
- **The link points at the storefront, not the API.** Laravel's built-in
  notification builds its URL from `route('password.reset')`, a named web route
  a headless API has no reason to define, so
  `Customer::sendPasswordResetNotification` is overridden to assemble
  `{storefront}/account/reset-password?token=…&email=…` and send it through the
  Feature 8 dispatcher. Email only — its SMS body is deliberately null, because
  a reset link is a credential and SMS is forwarded, screenshotted and read off
  lock screens.
- New config: `app.storefront_url`, from `STOREFRONT_URL`, defaulting to the
  first entry in `FRONTEND_URLS`.

⚠️ **The storefront has no reset pages yet.** `frontend/pages/account/` has
login, register, index, orders and settings. The backend is complete and
tested; two screens (request a link, set a new password) are needed before a
customer can actually use it. Note also that *profile editing* — listed
alongside password reset in the older note about customer auth — is still
outstanding.

**DIY reference photos.** `POST /booking-uploads`, then send the returned
`path` as `details.reference_image`. Until now the form recorded the
customer's *filename* and asked them to send the photo over WhatsApp — which
worked, but put the one thing the workshop needs to make the sandal on a
different channel from the order it belongs to.

**This is the only unauthenticated write-to-disk endpoint on the API** — guest
bookings are supported, so it cannot sit behind a login — and it is treated
accordingly: 5MB cap, an allowlist checked against file contents, a
`dimensions` rule that forces every upload through an image decoder (so a
renamed script that satisfies the mime check still fails), a
Laravel-generated storage name so a hostile filename never reaches the
filesystem, and 10/hour per IP.

`PruneOrphanedBookingUploads` runs daily and deletes unattached uploads older
than 24 hours. **Without it an unauthenticated upload endpoint grows the disk
without limit**, and every customer who picks a photo then changes their mind
leaves a file behind for good. Attached uploads are never pruned regardless of
age — the workshop may not make the sandal for weeks.

`reference_image_url` on `AdminBookingResource` is null unless the field holds
a path this API issued: historical bookings carry a filename there, and turning
that into a URL would give every one of them a broken image. The same prefix
check stops an arbitrary string being rendered as a link.

⚠️ **`DiyOrderForm.vue` still sends the filename**, so nothing changes for
customers until it POSTs the file first and sends the returned path. Validation
stays permissive so the current form keeps working in the meantime.

⚠️ **Uploads land on container-local disk**, which on Render does not survive a
redeploy — so a reference photo will vanish on the next deploy. That is the
pre-existing storage problem the audit lists as D3, not something this change
introduced, but this endpoint is the second feature now depending on it.

Backend tests: **358 passing**, up from 327. Both new suites were run against
Postgres as well as SQLite.

### 8 September 2026 — `/shop`'s filters were quietly wrong past 12 products

`GET /products` understood `category_id` and `featured` and nothing else, so
`frontend/pages/shop/index.vue` filtered **client-side over a single page of
12**. Every facet was therefore correct only while the catalogue fitted on one
page, and wrong with no error to notice after that. The page's own comment
said "the API is expected to filter server-side"; now it does.

`ProductFilter` implements the query string the storefront already sends —
`?type=&color=&size=&width=&category=&q=&sale=&sort=` — unchanged, because the
page was written against it. Within one facet the match is OR, across facets
AND, which is what the sidebar's checkboxes mean.

**Four decisions inside it:**

- **`sort=top-rated` is not honoured, and cannot be.** There is no ratings data
  anywhere in the system — reviews are unplanned scope with a built UI and no
  model (open decision 24). Inventing a `rating` column to satisfy a sort would
  be building the whole reviews feature by the back door, so an unrecognised
  sort falls through to the default instead. A shopper clicking "Top Rated"
  gets products, not a 422 — but the API does not pretend to have sorted.
- **`best-selling` sums `quantity`, not order lines.** One order for nine pairs
  is nine sales. It counts only orders where money settled and stayed, so a
  product everybody sent back cannot lead the best-sellers.
- **Colour is a substring match against colourway names**, mirroring the
  storefront exactly — a facet value of `tan` has to find "Tan Leather", which
  JSON containment cannot express.
- **Search covers the same fields as the storefront's own local predicate.**
  The page falls back to a bundled catalogue when the API is unreachable, and a
  search that returns different things depending on whether the API answered is
  a miserable bug to chase.

**The default sort is now featured-first, then newest.** The storefront labels
the unsorted view "Featured", so that is what the word had to mean.

Backend tests: **327 passing**, up from 302. 25 new, several of which
deliberately create more than one page of products — the old bug was invisible
on a small fixture, so a test that cannot see it is not a test.

#### Both database engines were actually exercised this time

Every clause was checked to compile on Postgres *and* SQLite rather than
assumed: `whereJsonContains` becomes `@>` on one and a `json_each` subquery on
the other; `LOWER(CAST(col AS text)) LIKE ?` works on both; `ILIKE` is
deliberately absent. **The full suite was run against a scratch Postgres
database as well as the SQLite default** — which is the remedy issue 29 asks
for, and it immediately found two things.

One was mine, caught before it shipped: `best-selling` first used `withSum`
plus an ordered alias, and a product that has never sold aggregates to NULL —
**Postgres sorts NULLs first under `DESC`**, so the best-sellers list would
have opened with everything that had never sold. It is now a correlated
subquery with `COALESCE(..., 0)`, ordered on directly, because Postgres also
refuses an output alias inside an ORDER BY expression.

The other two are **pre-existing test-harness failures on Postgres, not
production bugs** — see the new issue 36 below.

### 8 September 2026 — Feature 8: customers finally hear back

**Until today a customer paid and heard nothing.** There was no `app/Mail/` and
no `app/Notifications/` at all — the `OrderPaid` event existed with one
listener on it, and the second half of what that event was created for had
never been written.

Five triggers now dispatch, four of them the ones README Feature 8 names and
one from the brand document:

| Trigger | Fires on | Source |
|---|---|---|
| `order_placed` | `OrderPaid`, from the Paystack webhook | README Feature 8 |
| `order_shipped` | admin order status → `shipped` | §"Domestic Shipping" |
| `booking_submitted` | `POST /bookings` | README Feature 8 |
| `booking_confirmed` | admin booking status → `confirmed` | README Feature 8 |
| `waitlist_promoted` | a waitlisted booking promoted into a free place | README Feature 8 |

**Shape.** `NotificationChannel` is the same contract shape as `PaymentGateway`
and `DeliveryProvider`, for the same reason: the concrete SMS implementation
needs a credential nobody has, so the interface is what lets the rest be built
and tested now. `MailChannel` always runs; SMS resolves to
`FishAfricaSmsService` when credentials exist and `LogSmsChannel` when they do
not — the FakeGateway pattern, so the feature is exercised end to end either
way and the log says which one ran. Copy for all five messages lives in one
class, `TransactionalMessages`, so a promise cannot end up worded two ways.

**Four decisions worth knowing:**

- **Order confirmation hangs off `OrderPaid`, never off checkout.** An open
  payment session is a customer looking at a payment page, not a sale.
- **Status triggers fire on the transition, not the status.** Re-saving an
  already-shipped order sends nothing. Two tests cover exactly this.
- **`NotificationDispatcher` never throws.** Feature 8's acceptance criteria
  make notification failure non-fatal, so each channel is tried independently
  and a failure is logged and stepped over. A bounced text must not fail an
  order whose money has been taken and whose stock has been decremented.
- **Every timeframe in the copy is quoted from the brand document** — 48-hour
  processing, 1–2 day domestic delivery, the 7-day return window (read from
  `ReturnPolicy::WINDOW_DAYS`, not retyped). §22.3 forbids changing any of
  them, and an email is exactly where an invented one becomes a promise to a
  customer. A test fails if the confirmation stops saying 48 hours.

**Deliberately not built: workshop reminders and return-resolution notices.**
I had listed both in `BACKEND_REMAINING.md`, then dropped them — neither
document states either one, and §22 says not to invent a policy the brand
document does not state. Scheduling a reminder means choosing how far ahead it
goes out, which is a business decision, not a technical default.

**Phone numbers are normalised to E.164.** Ghanaian numbers are written locally
as `024 123 4567`, and that leading zero has to become +233 or every domestic
text silently goes nowhere — the kind of failure nobody notices until a
customer complains. Eight cases are covered.

**Still unverified:** `FishAfricaSmsService`'s request shape is written from
the README's description of the provider and has never run against the live
API. Expect to correct the token exchange and the send payload when keys land;
that is why they are in one small class behind the interface. The README also
asks for a sandbox test first — Ghana network delivery rates are explicitly
unverified.

Backend tests: **302 passing**, up from 280. One of them is end-to-end and
unfaked: a signed Paystack webhook goes in and a confirmation email addressed
to the customer comes out, which is the only test that would catch the listener
being unregistered. Another renders all five Blade templates for real, since
`Mail::fake()` does not and a broken template would otherwise pass.

### 8 September 2026 — the admin catalogue can finally read itself

**`GET /admin/products` and `GET /admin/products/{id}` did not exist.**
`routes/api.php` registered `POST`, `PUT` and `DELETE` for admin products and
no reads at all, so three shipped admin screens — `products/index.vue`,
`products/[id].vue` and `settings/seo.vue` — were pinned to fixtures with no
way off them. The public `GET /products` was never a substitute: it is scoped
`active()` and pages at 12, so a draft product was invisible to the screen
whose job is to manage it.

Both endpoints now exist on `products.view`, which every tier down to Intern
holds — reading the catalogue is not the same as repricing it. Reads are
deliberately unscoped, and support `?active=` (tri-state: absent means
everything, which is what the All tab wants), `?q=` over name and SKU,
`?category_id=` and `?per_page=` (default 100, capped 200).

**One latent bug fixed on the way past.** The write endpoints returned the
storefront's `ProductResource`, whose `base_price_ghs` is a bare integer — but
the admin app types product prices as `Money` (`{ amount, currency }`), so
every successful save was handing the client a shape it could not read. All
five endpoints now return the new `AdminProductResource`. Two tests moved to
the new shape with it; that is a deliberate contract change on endpoints whose
only consumer is the admin app.

The rolled-up `low_stock` flag tests each variant against its *own* threshold
rather than comparing summed totals — a product with 60 units of size 42 and
none of size 39 needs a restock, and the summed comparison would say otherwise.

Backend tests: **280 passing**, up from 272.

Also added at the repo root: **`BACKEND_REMAINING.md`**, a full audit of what
is left on the backend to make the app functional — 23 items in four buckets
(buildable now / blocked on a credential / blocked on a decision / production
readiness), with a suggested order. It is a point-in-time audit, not a second
status log; this file stays the running one.

### 28 August 2026 — `GOLD_COAST_TOKOTA.md` answers six open questions

The brand document landed at the repo root, and it is the source of truth for
business rules — §22 says so explicitly: do not invent a policy it does not
state, and do not change one it does. **Six things that had been sitting as open
decisions turned out to be written down in it.** `CLAUDE.md` now names it, and
where it and the README disagree it wins.

Backend tests: **272 passing**, up from 235. Migrations verified against a
scratch Postgres database as well as the SQLite suite, because two of them do
things SQLite would not have caught.

#### The role model finally matches what the dashboard presents (closes #12)

This was the oldest of the three-way disagreements: README says two tiers,
`admin_users.role` said two, the admin app implements four. §17 names the real
roster against tiers and §18 defines them, and §22.14 makes the Super Admin /
Admin / Staff model binding.

**The two middlewares are gone.** `EnsureAdminRole` and
`EnsureStaffOrAdminRole` could only ask "admin or not", and §18 does not divide
that way — an Admin may change prices and issue refunds but *"cannot modify
system-level settings [or] payment credentials"*, while Staff may adjust stock
but not price it. Both of those sit on the same side of a two-value check, so
**neither was enforceable**. There is now one middleware, `capability:<name>`,
and every admin route names what it needs.

- `App\Support\AdminCapability` is the matrix, and it is the **server-side twin
  of `admin/utils/permissions.ts`** — the frontend had already derived the same
  table from the same paragraph. Change both or neither; a capability in one and
  not the other is either a button that 403s or an action nobody can reach.
- `admin_users.role` is a plain string now, with `access_expires_at`,
  `access_extensions`, `job_title`, `avatar` and `last_active_at` beside it.
  `job_title` because §17 gives one for every person; the rest because the
  dashboard's Roles & access screen was built against them.
- **`intern` is kept**, though the document does not mention it. It is the
  fourth tier the business asked for and it already ships in the dashboard; the
  document does not contradict it. A lapsed intern still authenticates — it has
  to, or nobody can see why they are locked out — but holds no capabilities.
- **Team management moved from Admin to Super Admin.** So did the payments
  settings panel. Both follow directly from §18's sentence, and both changed a
  test's expectation rather than adding one.
- The seeded account is `super_admin`, not `admin`. An `admin` seed would leave
  a fresh database with nobody able to create the first real account.
- **The five people §17 names are not seeded.** The document gives their roles
  and job titles but no email addresses, and inventing credentials for real
  colleagues is not a seeder's job. **Someone needs to supply five email
  addresses** before handover, or the roster stays theoretical.

#### Paystack is the only gateway now — and Kirk has a small change to make

§13 names one payment provider, settling in Ghana Cedis, accepting Visa,
Mastercard, Verve, MTN/Telecel/AirtelTigo mobile money and bank transfer. §22.12
repeats it in a line. **Stripe is not mentioned anywhere in the document**, and
a dollar card payment is a card payment.

`PaymentGatewayFactory` therefore routes both currencies to Paystack; the
GHS/USD split is gone.

- **`PaystackService` is written and untested against the live API**, because
  `PAYSTACK_SECRET_KEY` is still empty. Everything but the key exists —
  transaction initialisation, verification, signature checking. Getting a test
  key is still an hour of somebody's time and it is still the critical path.
- **`POST /webhooks/paystack` exists**, with `processed_webhook_events` behind
  it. A replayed delivery creates no second payment and no double decrement, and
  there is a test that proves it rather than a comment claiming it. Amount and
  currency are checked against the order — a partial payment is not a completed
  sale.
- `OrderPaid` fires from the webhook, never from checkout: an open payment
  session is a customer looking at a payment page, not a sale. Its queued
  listener finalises the stock hold.
- **Kirk:** a USD checkout no longer returns a `client_secret`; it returns an
  `authorization_url` exactly as a cedi checkout does. The currency branch in
  `PaymentStep.vue` has nothing on the other side of it now. Redirect whenever
  `authorization_url` is present — correct today, and still correct if a second
  gateway is ever added back.
- **Flag for the business owner:** the README specified Stripe for USD and the
  brand document does not. If dollar settlement through Stripe is actually
  wanted, this is a factory change and the config binding is still there — but
  it needs saying, because right now the document and the README disagree and
  the document wins.

#### Returns and workshop types: two of the "unguessable" admin endpoints (narrows #28)

Both were open decisions purely because the README covers neither, so their data
model could not be guessed from a screen. §9/§21 and §15 write both out in full.
That turned them from questions into transcription.

**Returns** (`ReturnPolicy`) — seven days from *receipt*, three accepted reasons
(all of them the seller's error), four non-returnable categories, refunds in
7–14 business days on the original method, shipping refundable only when the
error was ours.

- **No customer-facing endpoint.** §9 gives one route in for a return —
  "Return / Exchange Contact: WhatsApp" — so a request arrives as a message and
  staff record it. A self-service portal is new scope.
- Two schema facts it needed: `orders.delivered_at`, because the window runs
  from receipt and `status = 'delivered'` said *that* it arrived but not *when*;
  and `products.is_returnable`, because §9 excludes custom and personalised
  products outright and the alternatives were `product_type` (the listing facet)
  and `tags` (free-text merchandising copy) — keying a refund decision off a
  badge name would let a rename change what customers are owed.
- Eligibility is assessed once and frozen. It is a decision made against the
  policy as it stood that day, and staff can override it: §9's "damaged through
  misuse" is a judgement made on seeing the pair.
- The one interpretation, flagged: §9 excludes sale items "unless defective",
  and separately lists three accepted reasons that are *all* faults. Read as
  covering all three. A size exchange on a clearance item is not covered, which
  is the case the wording exists for.

**Workshop types** — §15's six experiences, each with its own recurrence, slot,
duration and capacity ceiling.

- **A session had no name until now.** It was a date, a time and a seat count,
  so the storefront's booking page could not tell a Saturday Sip & Paint from a
  Friday Be a Shoemaker for a Day, and the admin Workshops screen had nothing to
  group under. Every session belongs to a type, and a session may not exceed its
  type's published ceiling (§22.15).
- **`GET /workshop-types` is public as well as admin.** Three of the six run
  only by appointment and so never appear in the session list — without it, half
  the published programme is invisible to customers.
- Read-only over the API: the days, times and capacities are published
  commitments and §22.3 forbids changing them without instruction. What changes
  day to day is a session scheduled against a type.

#### Four published figures were wrong, and one contradicted itself

Small, and the kind of thing nobody finds until a customer quotes it back.

- **The admin commerce panel said the returns window was 30 days.** §9 says
  seven. That figure appears nowhere in the document; an admin reading the panel
  would have promised four times the real window.
- **The delivery panel's ETA bands were guesses**, and two understated §8's
  published table — West Africa read "5-9 working days" against a published
  5–10, and the domestic label read "2-4" against a published 1–2. All of them
  now come from `DeliveryEstimates`, which is §8 transcribed, and the order
  response carries the band for its own destination plus the 48-hour processing
  time — so the confirmation page, the policy page and admin cannot quote three
  different numbers.
- **`diy_turnaround_estimate` was seeded as "2-3 weeks"**, against §16's DIY
  sandal kit row of 1–2 business days. The storefront's DIY form quotes that
  string directly. The five per-type tiers were already right; the single string
  contradicted the table beside it.
- §12, §14 and §24 gave four brand facts nothing held — the Haatso address, the
  Mon–Sat 9–5 trading hours, the default greeting and the tagline. All four are
  `site_settings` columns now, so the provisional phone number §12 flags can be
  corrected without a deploy.


Newest first. Everything from 18 August onward, and all of it is committed and
pushed to `dev`.

### 26 September 2026 — `main` merged into `feat/backend`

Brings Kirk's WhatsApp channel work (`12ef9fb`, PR #17) onto the backend branch.
The only textual conflict was this file. **The dangerous overlap merged without a
conflict:** both branches added columns to `site_settings`. Kirk's
`2026_08_27_000200` migration adds `whatsapp_greeting` and `business_hours`.
The backend's `2026_08_28_090400` added `business_hours` again, plus
`greeting_message`, which holds the same §14 greeting under another name. On a
fresh database `migrate` would have stopped on "column already exists".

Resolved in favour of Kirk's names, because the storefront and the admin
WhatsApp screen already read them (`whatsappGreeting`, `businessHours`).
`2026_08_28_090400` now adds only `address` and `tagline`. `greeting_message`
no longer exists, and `UpdateSiteSettingRequest` validates `whatsapp_greeting`
(max 2000). Before this, the admin screen's greeting field was silently dropped
on save. The seeded `business_hours` is Kirk's short form
(`Mon–Sat · 9am–5pm GMT`), because it fills the announcement bar. It gives the
same hours as §14. All 358 backend tests pass.

### 27 August 2026 — hardening

Stage 8. FX staleness, a baseline rate limit, and **four bugs in the deploy
config that would each have broken something in production.**

#### The deploy blueprint was wrong in four ways

None of these show up locally, which is exactly why they were still there.

1. **Nothing ran the scheduler.** `RefreshFxRate` (hourly) and
   `ReleaseExpiredReservations` (every five minutes) are registered in
   `routes/console.php`, but Laravel's scheduler needs something to call
   `schedule:run` every minute and `render.yaml` had no cron service. Neither
   job would ever have been dispatched — the FX rate would have sat on its
   seeded placeholder forever, and **expired checkout reservations would have
   held stock permanently.** Added as a `cron` service on `* * * * *`.
2. **Nothing ran the queue.** `QUEUE_CONNECTION=database`, and both scheduled
   jobs are dispatched with `Schedule::job()` — so even with a scheduler they
   would have piled up in the `jobs` table untouched. Added a `worker` service
   running `queue:work --tries=3 --max-time=3600`.
3. **The FX key had the wrong name.** `render.yaml` set `FX_RATE_API_KEY`;
   the code reads `EXCHANGERATE_HOST_KEY`. Nothing would have matched, so the
   FX provider would have stayed unauthenticated in production. Fixed, along
   with **twelve other env vars the code reads that the blueprint never set** —
   both webhook secrets, both publishable keys, the courier base URLs, the mail
   config, and the queue/cache/session drivers.
4. **`storage:link` was never run.** `public/storage` is gitignored, so every
   image uploaded through the admin media library would have 404'd. Now in the
   container's boot command, idempotent.

The three backend services share an `envVarGroups` entry rather than
triplicating thirty variables; DB credentials stay per-service, since
`fromDatabase` is only valid there. Blueprint verified as parsing.

#### FX staleness now affects what we charge, not just what we say

`isStale()` existed and `FxRateResource` reported it, but **nothing acted on
it** — `ProductResource` priced USD off a rate of any age, and checkout locked
one.

New `getUsableRate()`: the rate, but only if it is safe to charge money
against. `getCachedRate()` still serves the last known value however old,
because a provider outage must never break product reads (Feature 2 edge case).
That is the right answer for *displaying* a price and the wrong one for
*charging* it.

- **Products** now drop `price_usd`/`compare_at_usd` when the rate is stale.
  The storefront already falls back to cedis when they are null, so an outage
  degrades to "priced in GHS" rather than quoting a dollar figure checkout
  would then refuse — the worse failure, because the customer only finds out at
  the payment step.
- **USD checkout** is refused on a stale rate, with the same 503 as no rate at
  all. GHS checkout is unaffected; it never touches the rate.
- **`/fx-rate` still serves a stale rate flagged `is_stale: true`** — that is
  what the endpoint is for.

#### Rate limiting

A baseline `throttle:api` on every API route, 120/minute keyed by user then IP
so an office NAT does not share one budget. Routes with tighter needs keep their
own — checkout 20/min, feedback 10/min, login its per-email+IP lockout. There is
a test asserting the storefront's inventory polling stays comfortably inside it.

### 27 August 2026 — DIY turnaround tiers

`GET/PUT /admin/settings/diy-turnaround`. **23 of the admin app's 30 paths are
now real**, and the 7 that remain are all genuine questions for the business
owner rather than work anyone can just do.

I had called this one a five-minute routing job. It was not: the admin Workshops
screen asks for a **list of five turnaround tiers** keyed by order type, not the
single `diy_turnaround_estimate` string that already existed. Still plainly
buildable — the shape is fully determined by the screen — just not trivial.

- **Stored as `jsonb` on `site_settings`, following `announcements`.** Five lines
  of editorial copy the brand rewrites; never queried, never joined.
- **It lives on the SiteSetting controller, not SettingsController.** The other
  `/admin/settings/*` endpoints are read-only reflections of `.env`; this one is
  content, and it is writable. It is routed under the settings prefix only
  because that is where the admin screen looks for it.
- **Admin writes, Staff reads** — the README lists the DIY turnaround estimate
  under Site Settings, which is Admin-tier.
- **`estimate` is free text.** "1-2 business days" and "1-3 weeks (depending on
  quantity)" are both real answers; forcing a number would make the second
  unsayable.
- **The single `diy_turnaround_estimate` string stays.** `DiyOrderForm.vue`
  quotes one figure and has no order-type selector to pick a tier with. Both are
  on the public `/site-settings` response now, so **Kirk can switch the form to
  per-type with no further API work** whenever the form grows a selector.

Seeded with the five tiers the screen was designed against, so a fresh database
shows real content rather than an empty list.

### 27 August 2026 — customers, team, shipments, charts, media, settings

Six endpoint groups that had no README spec but an obvious shape. **22 of the
admin app's 30 paths are now real.** Building these was cheaper than deciding
whether to; only the eight whose data model genuinely cannot be guessed from a
screen are still open (see decision 28, now much narrower).

- **Team management is Admin-only, and it is not optional.** The README requires
  two-tier roles but never says who creates a Staff account. Without this the
  seeded admin is the only account that can ever exist, and there is no way to
  onboard a staff member after handover without a developer and a database
  console. Three guards: you cannot change your own role, cannot delete your own
  account, and the last remaining admin cannot be deleted.
- **Shipments are a view over orders, not a second table.** A shipment *is* an
  order that has been paid for and has somewhere to go; a parallel table would
  be two records that can disagree about the same parcel. A shipments table
  earns its place the day Feature 5 needs part-shipments, not before.
- **Customers are read-only.** Their details are theirs to change; deletion is a
  data-protection policy question, not a button.
- **Chart revenue is GHS only, and traffic series are `null` not `[]`.** One
  line cannot honestly mix two currencies, and an empty traffic array renders as
  a chart showing no traffic — a different and false claim from "we are not
  measuring this". Feature 11 is unbuilt. **Kirk: those three need to tolerate
  null.**
- **The media library is what makes `products.images` fillable at all.** Before
  it, a product photo could only be added by editing seed data. Uploads are
  validated on file *contents* (mime + a `dimensions` rule that forces the file
  through an image decoder), not the extension or the client's Content-Type, so
  a renamed script fails twice. The stored path is generated by Laravel, so a
  hostile filename never reaches the filesystem.
- **The settings panels are read-only reflections of config, and mask secrets.**
  Publishable keys show their last four characters; secret keys are reported
  only as present or absent. An admin panel that displays a live Stripe secret
  turns a session compromise into a payments compromise. `*_enabled` means a key
  is genuinely configured, so the panel cannot claim payments work when they do
  not — both gateways report `false` today, truthfully.

**Two things found while building it:**

- **`config/services.php` had no entries for Paystack, Stripe, Yango, DHL or
  Fish Africa.** `.env.example` has carried those names since scaffolding but
  nothing read them, so `config('services.paystack.secret')` was always null —
  including inside `PaymentGatewayFactory`, which was therefore falling through
  to `FakeGateway` for the right reason **by accident**. All five are bound now,
  so that check is real and the settings panel can report honestly.
- **`public/storage` did not exist.** `php artisan storage:link` had never been
  run, and the symlink is gitignored. Every uploaded image would have 404'd.
  Created locally — **this must run on deploy**, and it belongs in the Render
  build command.

### 27 August 2026 — the native CMS

Blog, pages, site settings, newsletter and catalogue taxonomy. **Every endpoint
README Feature 9 specifies now exists** — 16 of the admin app's 30 paths.

**Stored XSS is closed.** Every rich-text body submitted to `/admin/blog` or
`/admin/pages` passes through `HtmlSanitizer` before storage, so what is in the
database is already safe to render. Server-side is the point: the editor may
strip scripts in the browser, but the browser is not the trust boundary —
anything that can POST to the endpoint can post anything.

HTMLPurifier rather than a hand-rolled allowlist, deliberately. Getting this
right means handling malformed markup, nested encodings, `javascript:` URLs,
CSS expressions and mutation-XSS, and hand-rolled sanitisers are a known source
of bypasses. Verified against `<script>`, `onclick`, `onerror`, `javascript:`
hrefs, `<iframe>`, `<style>` and `<svg/onload>` — all neutralised, formatting
preserved. `target` is not in the allowlist at all, which sidesteps
`window.opener` rather than mitigating it.

Other decisions worth not re-litigating:

- **Pages can be edited but not created or deleted.** Page slugs are storefront
  routes, so inventing one publishes a page nothing links to and deleting one
  breaks a live URL. `POST` and `DELETE` return 405. New pages stay a code
  change.
- **A blog slug is derived from the title once and never silently re-derived.**
  A published post's slug is a URL somebody may already have linked to.
- **The admin blog index lists drafts and scheduled posts**; the public one
  still shows only what is live. An editor has to be able to find the thing
  they have not published yet.
- **Site Settings: Admin writes, Staff reads.** Writing is named in the
  README's two-tier rule; reading is open because the WhatsApp number and
  contact details appear on screens Staff work in.
- **`whatsapp_number` must be 6-15 digits with no punctuation.** It is
  interpolated straight into a `wa.me` URL site-wide, and a number with spaces
  or a leading `+` produces a link that silently goes nowhere. There is a test
  for the full round trip the README asks for: change it in admin, see it on
  the public endpoint, no deploy.
- **The newsletter CSV export is streamed and chunked**, not built in memory.

**Two bugs fixed on the way past, both pre-existing:**

- **A GET returned 201.** `SiteSetting::current()` lazily creates the single
  settings row, and Laravel's `JsonResource` answers 201 whenever its model
  `wasRecentlyCreated` — so the very first read of `/site-settings` after a
  fresh deploy answered `201 Created`. This hit the **public** endpoint too,
  not just admin. Both now set 200 explicitly.
- **11 security advisories in `composer.lock`**, on `guzzlehttp/guzzle` (5, one
  high — a host-check bypass) and `league/commonmark` (6). Both are transitive
  Laravel dependencies, neither came from this change. Resolved by a
  within-constraint update — guzzle 7.14.2 → 7.15.5, commonmark 2.8.3 → 2.10.0,
  no majors, no removals. `composer audit` is clean. Worth a periodic re-run;
  this repo already rejected Laravel 11 over exactly this class of thing.

**New dependency:** `ezyang/htmlpurifier`. Its definition cache lives in
`storage/app/htmlpurifier`, which is already gitignored.

### 27 August 2026 — the admin operations API

Orders, bookings, workshop capacity and dashboard metrics. Eleven of the admin
app's thirty API paths now exist.

- **Admin gets its own order resource, and the difference is real.** Money is
  `{ amount, currency }` here rather than a bare integer — the admin app's
  `Money` type makes the pair inseparable — and `payment_reference` is present.
  It is withheld from customers because it is the gateway's internal id, but it
  is exactly what someone reconciles against a Paystack dashboard.
- **Order search covers the shipping address, not just the customer record.**
  Guests have no Customer row, so searching only `customers` would make half
  the orders unfindable by name.
- **`refunded` is Admin-only, enforced on the submitted value rather than the
  route.** The same endpoint is legal for Staff right up until they ask for a
  refund. The 403 carries a sentence rather than a raw blob, which the README
  asks for explicitly.
- **Promoting a waitlisted booking re-checks capacity under a row lock.** It is
  the one status change that can oversell — every other transition moves a seat
  the booking already holds. Two staff promoting from the same waitlist at once
  must not both land in the last seat.
- **Two guards on sessions**, both returning 422 with the number of people
  affected: capacity cannot be cut below the seats already taken, and a session
  with bookings cannot be deleted. Either would leave someone turning up to a
  seat that no longer exists.
- **Revenue on the dashboard is split by currency and never summed.** Adding
  GHS and USD needs a rate, and that rate would then disagree with every
  order's own locked `fx_rate_applied`.
- **`unreadMessages` and `openReturns` come back `null`, not `0`.** There is no
  inbox and no returns table. A confident zero reads as "no open returns"
  rather than "returns do not exist" — and this app's own rule is that invented
  numbers must look invented. **Kirk: the type says `number`, so those two need
  to tolerate null.**

**Caught while writing it:** the order search was first written with Postgres's
`ILIKE`, which does not exist in SQLite — and `phpunit.xml` runs the suite on
`sqlite`. It would have passed in production and thrown in CI, or the reverse
had it gone the other way. Now `LOWER(...) LIKE`, with a small helper for the
JSON path since Postgres wants `col->>'key'` and SQLite wants `json_extract`.
Verified against both. **Worth knowing generally: the test suite does not
exercise the production database.** Every `jsonb` column is plain JSON under
test. Nothing is wrong today, but that gap is where this class of bug lives.

**The bigger finding, and it needs a decision.** The admin app calls thirty
distinct endpoints. Only five of the nineteen still missing are specified in
README Feature 9 (blog, pages, site-settings, newsletter, categories). The rest
— returns, shipments, media, a three-endpoint inbox, an audit log, team
management, customers, workshop types, dashboard charts and six settings
sub-resources — **have no model and appear nowhere in the README.** This is the
same pattern as `ProductReviews.vue`: a screen was built past the spec and now
implies backend scope nobody has budgeted. Full table in
`docs/api-contract.md`. **Awaiting a decision on which of those are launch
scope.**

### 27 August 2026 — customer accounts and feedback

`POST /register`, `POST /login`, `POST /logout`, `GET /me`, `GET /orders`, and
`POST /feedback` with its admin read side. Sanctum SPA cookie sessions on the
`web` guard, mirroring what `AdminAuthController` already does on `admin`.

`composables/useAuth.ts` spelled out exactly what the backend needed and every
claim in it checked out — `Customer` extends Authenticatable with hashed
casting, `web` is wired to the `customers` provider, `passwords.customers` is
configured. Only the controller and routes were missing.

- **Customer routes are guarded with `auth:web`, not `auth:sanctum`.**
  `config/sanctum.php` has `'guard' => ['web', 'admin']`, so `auth:sanctum`
  would have let an **admin** session satisfy a customer route — and
  `$request->user()` would then be an `AdminUser`, whose id could collide with
  a real customer's and hand back someone else's order history. There is a test
  that signs in as an admin and asserts `/me` and `/orders` both 401.
- **`GET /orders` scopes to the session and takes no customer parameter.** The
  only safe answer to "whose orders?" is "the session's".
- **Registration deliberately does not adopt an existing passwordless row.**
  Nothing creates them today — guest checkout leaves `customer_id` null rather
  than writing a Customer. If post-purchase account creation ever does, letting
  registration claim one would hand anyone who knows a customer's email their
  whole order history. Any future claiming flow needs an emailed confirmation
  link, and there is a comment in `RegisterCustomerRequest` saying so.
- **Login is throttled per email + IP**, not per email, so nobody can lock a
  real customer out by hammering a known address from elsewhere.
- **Feedback is unauthenticated, so `message` is capped at 5,000 characters**
  and the route is throttled. A `customer_id` in the body is ignored; it comes
  from the session or not at all. The admin side is read-only — feedback is a
  record of what someone said, and a panel that can quietly edit it is worse
  than one that cannot.

**Fixed on the way past:** `OrderFactory` and `OrderItemFactory` were left out
of sync by yesterday's checkout migration — `reference` and `product_name` are
both NOT NULL now, and neither factory set them. No test had used them yet, so
the suite stayed green while `Order::factory()->create()` would have thrown for
the next person to try it. Both now set the columns they need.

**Kirk — this is the one you have been waiting on.** `useAuth.ts` lists the four
steps to turn accounts on; all of them are now unblocked. `AUTH_ENABLED` → true,
swap the three `simulate()` bodies for `GET /sanctum/csrf-cookie` then
`POST /login | /register | /logout` with `credentials: 'include'`, and add the
route middleware to `/account/orders` and `/account/settings`. `GET /orders`
gives that first page real data. Full shapes in `docs/api-contract.md`.

### 27 August 2026 — checkout and orders

`POST /checkout/session` and `GET /orders/{reference}`. The transactional half
of Feature 4, up to the point where a real gateway would take money.

A session re-prices every line from the database, quotes shipping *before*
payment, locks the FX rate for USD orders, reserves stock through the existing
`InventoryReservationService`, creates the order, and only then opens a gateway
session — all in one transaction, so a failure at any step rolls the order away
and releases what it had already held.

- **No prices are accepted from the request.** The client sends an inventory
  item and a quantity; everything about money is read server-side. There is a
  test that posts a `unit_price` of 1 against a ₵600 product and asserts the
  order still says ₵600.
- **`GET /orders/{reference}` is addressed by reference, never by id, and
  `/orders/1` is a 404.** Guest checkout means the endpoint cannot sit behind
  auth, and an order carries a name, an email and a home address — a sequential
  id would let anyone walk the order table by counting. References are `GCT-`
  plus 12 characters from an alphabet with no O/0 or I/1, since customers read
  them aloud over WhatsApp. The route is throttled on top. **This is the one
  decision in here I would not quietly change later.**
- **`payment_reference` is not in the response.** It is the gateway's own id
  and it is internal.
- **Order lines snapshot `product_name` and `variant_label`.** `product_id` is
  `nullOnDelete`, so a hard-deleted product must not take the name off a
  historical receipt. `slug` and `image` still come from the live product and
  go null when it is gone — those are presentation, not record.
- **The concurrency criterion is now a test, not a claim.** Two checkouts for
  the last unit: one order, one 409, and the loser is refused before any
  charge. Also tested — a two-line order where the second line is short leaves
  neither an orphan order nor a stuck reservation.
- **USD with no cached FX rate is a 503, not a guessed rate.** Pricing an order
  on a fallback rate loses real money on every unit sold.

**What is deliberately fake, and loudly so:** `PaymentGatewayFactory` resolves
`FakeGateway` in every environment and logs that it did, because every Paystack
and Stripe key in `.env` is still empty. It shapes its response like the real
thing — authorization URL for GHS, client secret for USD — so the storefront's
branching can be built now, but it never moves money and never confirms
anything. An order it opens stays `pending` until a webhook says otherwise,
which is exactly how the real gateways behave. Nothing downstream can come to
depend on a fake payment having "succeeded".

`YangoService` and `DhlService` are the same shape: the real interface, static
rate tables inside. Ghana standard ₵25 and free over ₵1,500 — **matched to what
the product page already promises**, because a checkout that contradicts the
product page is worse than one that is merely approximate. Express ₵50.
International ₵350 / ₵600. Live quotes change only the body of `quote()`.

**Kirk — two things are yours now.** `PaymentStep.placeOrder()` can stop
simulating and post the body it already documents; the response gives you
`payment.authorization_url` (GHS) or `payment.client_secret` (USD), and the
order's `reference` is what `/order-confirmation/{...}` should be handed, not
the id. Full request/response in `docs/api-contract.md`.

### 27 August 2026 — Feature 3's read endpoints

`GET /products/{slug}/stock` and `GET /admin/inventory`. Both are exposure
rather than construction: `InventoryReservationService` already did the hard
part (`SELECT … FOR UPDATE`, correct concurrent-hold semantics) and
`ReleaseExpiredReservations` was already scheduled. `useInventoryPolling` had
been polling into the void since it was written.

- **The stock endpoint reports *sellable* stock, not the raw column.** A unit
  held by someone else's in-progress payment is not purchasable, and offering
  it is worse than showing it as gone. It keeps the key name the composable
  already reads (`quantity_available`) — the storefront's sense of "available"
  has always meant "available to buy".
- **It also returns `size_availability`, which nothing reads yet.**
  `ProductPurchasePanel` takes a `liveStock` prop as a per-size map, and
  `[slug].vue` doesn't pass it — the composable only surfaces the aggregate.
  Sending the map now means wiring those together is a frontend change with no
  second API round trip. **Kirk: that connection is yours and it is small.**
- **`/admin/inventory` deliberately reports the opposite number.** Its
  `?low_stock=true` filter compares raw `quantity_available <=
  low_stock_threshold`, ignoring reservations, because it answers "what do we
  need to make more of" — a reserved unit is still on the shelf. Rows carry
  both counts plus `sellable_quantity`; "12 in stock, 11 spoken for" is a very
  different operational picture from "12 in stock". Tests pin both readings so
  nobody later "fixes" one into the other.
- **Admin *and* Staff can read it.** Restocking is day-to-day operations, not a
  pricing decision — `staff_or_admin`, not `admin`.

**Fixed on the way past, and it predates this change:** an unauthenticated
request to any `/api/*` route returned **500, not 401**, unless it sent
`Accept: application/json`. Laravel's `Authenticate` middleware was redirecting
guests to a `login` route this app has no reason to define — both frontends own
their own login screens — and the lookup threw. The admin SPA always sends the
header, so nobody had seen it; anything else hitting an API URL got an HTML
stack trace where a 401 belonged. `redirectGuestsTo` now returns null for
`api/*`. This affected the already-shipped `/admin/me` and every admin route,
not just the new one.

### 27 August 2026 — the product API contract closed

The storefront's `ApiProduct` type declared **thirteen fields that
`ProductResource` never sent**. Every page built against them had been falling
back to `DESIGN_PRODUCTS` for months, and nobody found out, because every
storefront fetch ends in `.catch(() => null)` — a broken endpoint and a working
one looked identical in the browser.

Eleven of the thirteen now exist end to end: `compare_at_ghs`, `product_type`,
`departments`, `widths`, `tags`, `color`, `colors`, `is_pre_order`,
`description_heading`, `model_note`, `cost_breakdown`. Migration, model casts,
`ProductResource`, factory, seeder and tests, plus a new
**`docs/api-contract.md`** that is now the shared source of truth. Change a
response shape, change that file in the same commit.

Things in it that are not obvious:

- **Two whole sections of the product page were about to vanish.** `[slug].vue`
  guards its reviews block and its Transparent Pricing block with `v-if`, so
  the moment a real API response replaced the fixture, both would have
  disappeared. `cost_breakdown` is now sent; reviews are deliberately not — see
  below.
- **`sizes` was returning integers.** PHP silently casts numeric array keys to
  ints, and the listing's size facet compares against strings, so
  `['39','40'].includes(39)` is false — the size filter would have matched
  nothing, silently, forever. `getSizesAttribute` now casts back.
- **`compare_at_usd` is derived on the same `FxRate` read as `price_usd`.** Two
  separate reads could straddle an hourly refresh and show a "sale" where the
  was-price converted lower than the selling price.
- **`ProductFactory` seeded `'images' => []`.** That is why every seeded
  product's detail page was a bare grey frame: `ProductGallery` has no
  placeholder fallback, unlike `ProductCard`, so the omission was invisible on
  the listing and total on the detail page. The factory now seeds a real photo,
  and there is a test that fails if that regresses.
- **The six designed products are now seeded for real.** `ProductSeeder` reads
  `backend/database/data/design-products.json` (since replaced by `products.json`, 30 Sep) — copy, photography, pricing and
  per-size stock, generated from the frontend fixture rather than
  hand-transcribed, so the two cannot drift. A seeded database now looks like
  the approved mockup instead of like faker ("Molestiae Hic Veritatis").
  Faker products are still created on top so pagination and the filters have
  more than six rows to work against.
- **The design's deliberate zeroes are seeded too**, which is what makes the
  struck-through sizes and the OUT OF STOCK badge actually appear locally.

Also fixed, both found while tracing the above:

- **`frontend/pages/index.vue` was fetching `/posts?limit=5`.** The route is
  `/blog-posts`. It had been 404ing into the fixture fallback since it was
  written.
- **`/blog-posts` ignored `limit` entirely**, so fixing the path alone would
  have handed the home page nine posts for a five-post strip. It now honours
  `?limit=`, clamped to 1–24.

**Left as is:** the listing filters still run client-side over a 12-per-page
API response, so they only ever see the first page. Harmless at six products,
a correctness bug at sixty. Recorded in `docs/api-contract.md` under "Known
gaps"; server-side filtering is the fix.

### 27 August 2026 — the WhatsApp channel, built out

Feature 6 was implemented but shallow. An audit of all sixteen call sites found
**eleven sending the same generic message** ("Hi! I have a question about your
sandals.") — from the cart, the stores page, an order enquiry — so the business
opened every one of them not knowing what it was about; **six places telling the
customer to use WhatsApp with nothing to click**; and **no WhatsApp at all on the
order-confirmation success screen**, the highest-intent moment on the site.

This pass makes the channel match what the three source documents actually
specify.

**One message catalogue — `frontend/utils/whatsapp.ts`.** README Feature 6 says
the number and default message must come from `SiteSetting`, "not hardcoded in
multiple places". That was true of the number and false of the messages. There
is now one typed builder per intent, and the intents are the five the brand's
own WhatsApp auto-reply enumerates: shop sandals · Sandal Sip & Paint · school
or group tour · partnerships and bulk orders · sustainability. Arriving already
in one of those lanes saves the first two messages of every conversation.

One thing to know if you add a product: `withArticle()` exists because half the
catalogue is "The Kentehene Collection" and half is "Flavourful Cross Slippers",
and a fixed `the ` prefix produced "order the The Kentehene Collection".

**`useWhatsApp` had a real bug.** It interpolated the stored number raw. The
settings field asks for "international format, including the country code" and
the admin app's own fixture stores `+233257534297`, so a perfectly reasonable
saved value produced a URL containing a literal `+` and spaces — **and it still
rendered as a working button**. That is exactly the edge case Feature 6 calls
out. The number is normalised to digits now, and anything with too few digits
left resolves to `null`, which every caller already treats as "render nothing".
Also: no more bare trailing `?text=` when there is no message, and an
empty-string message falls through to the configured default instead of
suppressing it.

**One affordance component — `components/common/WhatsAppLink.vue`.** There were
five labels and three button treatments for the same action. This owns the
`v-if` guard, the 44px target, `rel="noopener noreferrer"`, the glyph and the
analytics click, in four variants (`outlined` / `solid` / `gold` / `quiet`).
`gold` is the approved mockup's gold-on-black About button.

**Analytics.** `whatsapp_click` fires with a `source` naming the affordance.
Deliberately outside Feature 11's four standard e-commerce events: WhatsApp is
the only path that can complete an order while payment is inert, and it was the
one conversion route with no measurement at all. The admin dashboard already
renders a "WhatsApp" traffic-channel tile with nothing behind it — this is what
can eventually feed it.

**Settings caught up with the admin app.** `admin/types/settings.ts` already
declared `whatsappGreeting` and `businessHours`, and the admin WhatsApp screen
already bound inputs to both — the API simply never returned them. Both columns
exist now, seeded from the brand guidelines: the greeting is the full "Default
Greeting Message", and the announcement bar's business hours moved out of a
hardcoded constant into `SiteSetting` (its own comment had asked for this). The
greeting is WhatsApp Business profile copy — stored so the owner manages one
copy of it, never rendered on the storefront.

**`runtimeConfig.public.whatsappNumber` is no longer dead.** It was declared,
documented in `.env.example`, and read nowhere. It is now the fallback when
`GET /site-settings` is unreachable — without it a single failed request removes
the only working ordering channel from every page at once. The database value
always wins, so the "no deploy" criterion holds.

**New surfaces**, each answering a specific line in the specs:

| Surface | Why |
|---|---|
| About — gold **Chat on WhatsApp** on the dark band | The approved mockup. The band was Instagram-only, so the page's closing CTA pointed at a feed rather than at the channel that can take an order. |
| Order confirmation — **Track this order on WhatsApp**, with the order number | Brand guidelines: "shipping updates via email or WhatsApp once dispatched". |
| `/help/returns`, `/help/shipping`, `/help/bulk-orders` — slug-aware CTA | Guidelines: a return or exchange is *initiated* on WhatsApp. All three articles said "message us" and gave nothing to tap. |
| Booking — a **By appointment** block | Three of the six experiences in the guidelines (Corporate Team Building, Cultural Craft, International Visitor) run by appointment, so they have no `WorkshopSession` and never will. WhatsApp was their only possible route and they had none. |
| Size guide, shop empty state, accessibility statement | Sizing is the commonest pre-purchase question; much of the catalogue is made to order, so "no results" is often "not right now"; and asking someone who is struggling with the page to fill in a form is the wrong way round. |

**Six dead ends closed** — `SessionPicker` (no sessions), `OrderSummary`
(discount codes), both booking-form error states, and the returns and
accessibility articles. `CommonInlineNotice` gained an `action` slot for this:
a notice that explains a dead end can now offer the way out of it.

**A z-index collision, found on the way.** The product page's phone-only sticky
Add-to-Cart bar and the floating WhatsApp button are both fixed to the bottom of
a phone viewport and were both at `z-40`, overlapping in the right corner. The
first fix put the bar on top and hid the button completely — it is a full-width
white band. The button sits above it now (`z-45`, added to the scale in
`tailwind.config.ts`) and the bar carries right padding so its own button never
runs under the circle. The stacking order in `layouts/default.vue` documents it.

**Verified:** with no number configured, **zero** `wa.me` links render on `/`,
`/shop`, `/about`, `/booking` or `/help/returns`. With `+233 25 753 4297` set,
every link on twelve routes resolves to `https://wa.me/233257534297` — the
normaliser and the env fallback both work. Messages were read back from the DOM
on each surface: the size clause appears only once a size is picked, the cart and
checkout messages list each line and quote the subtotal in cedis, and each
by-appointment card names its own experience. `whatsapp_click` fires with
`{ source: "product-card" }` against a `gtag` stub. Build and
`check:responsive` clean.

### 27 August 2026 — the category row collapses on scroll

The header's third row (Best Sellers · Sandals · Ahenema · Sale) now folds
upward as soon as the page starts moving and drops back down at the top. The
header keeps its identity and its controls the whole way down a page without
holding 159px of viewport to do it — measured, it is **159px at the top and
103px once scrolling**.

This is the answer to the "worth a look" note in the sticky-header entry below.
The announcement strip stays put; it is two short lines and it carries the
currency toggle.

Four things in it that are not obvious:

- **Two thresholds, not one** (collapse above 16px, expand at or below 4px).
  With a single value the row flickers whenever a scroll settles right on it,
  and iOS rubber-banding reports negative offsets at the top of a document.
- **The state is derived on mount, not assumed.** A restored scroll position or
  a `#hash` landing starts mid-page, where the row should already be closed.
- **Focus re-opens it.** A collapsed row is 0px tall, so it cannot be tabbed
  into — a keyboard user halfway down a page would lose the category nav
  outright. `focusin`/`focusout` hold it open; the pointer path never reaches
  this because there is no height to hover.
- **An open mega menu is closed when the row collapses**, or the panel would
  hang off a row that is no longer there.

`max-height` rather than `height`, since the row is a single non-wrapping line
at a stable 56px and max-height animates without measuring at runtime.
`overflow-hidden` is what actually clips it. The transition is behind
`motion-safe:`, so a reduced-motion visitor gets the same collapse without the
travel.

**Left as is:** `scroll-padding-top` is still 11.5rem at `md`, which clears the
*expanded* header. An anchor now lands about 80px below the collapsed header
rather than 25px. Generous, but never hidden — and tightening it to the
collapsed height would put a heading underneath the header for any anchor near
the top of a document, where the row is still open. Whitespace over overlap.

### 27 August 2026 — the header is sticky

`Header.vue` is `sticky top-0` rather than `relative`, matching the approved
mockup, which wraps the announcement strip *and* the nav rows in one sticky
block. The whole chrome travels: the announcement bar, the logo row and the
category row. Currency, search and the cart are reachable from anywhere on a
page now.

**Anchors are handled once, in `main.css`, not per target.** A sticky header
covers the top of the viewport for *every* in-page anchor on the site, so the
offset is `scroll-padding-top` on `html` — 7rem below `md`, 11.5rem above it,
which is the header's own height at each breakpoint plus a little air. Putting
`scroll-mt` on individual targets would mean remembering it on every new anchor,
and forgetting is silent: the heading just lands under the header. Verified —
`/about#progress` lands 144px down against a 91px header on a phone, and 216px
against a 159px header at 1440.

**The mobile drawer gained `max-h-[calc(100dvh-7rem)] overflow-y-auto`.** It
lives inside the header, and a sticky element taller than the viewport cannot
be scrolled to the bottom of — with three categories expanded it would have
trapped its own last links.

**Worth a look:** the header is 159px at desktop — announcement strip, logo row,
category row. That is a lot of permanently-occupied viewport, and it is the
price of the earlier decision to keep both nav rows. Dropping the announcement
strip out of the sticky region (letting it scroll away while the nav stays) is
a two-line change if it proves too heavy in use.

The checkout has its own header (`layouts/checkout.vue`) and is deliberately
**not** sticky — Shopify's checkout header is not, and a checkout with fewer
fixed distractions is the whole point of that layout.

### 27 August 2026 — checkout rebuilt as a Shopify-style checkout

`/checkout` now looks like a standard Shopify checkout: stripped chrome, a
`Cart › Information › Shipping › Payment` breadcrumb, the form in a measured
column on the left, and the order summary in a tinted panel bleeding to the
right edge of the viewport. Below `lg` the summary collapses into the "Show
order summary" bar Shopify puts above everything.

**New `layouts/checkout.vue`.** A single centred logo and a row of policy links,
nothing else. Shopify strips its checkout for the reason every checkout is
stripped — a nav bar at the payment step is a row of exits — and the mega menu,
search panel and footer columns are all exits. Two things are kept that Shopify
has no equivalent for:

- **`CartDrawer`**, because "Return to cart" has to open something and this
  app's cart is a drawer, not a page.
- **`WhatsAppButton`**, because README Feature 6's acceptance criteria say it is
  visible on *every* storefront route, and it is currently the only way to
  actually complete an order while payment is inert.

**It stays three steps** rather than becoming Shopify's newer one-page checkout.
The step machinery here is real — Information validates before it will advance —
and collapsing it would mean either throwing that away or validating a whole
page at once.

**`CartSummary` → `OrderSummary`**, rebuilt to the Shopify pattern: square
thumbnails with the quantity on a badge on the corner, a discount-code row, then
subtotal / savings / shipping / total with the currency code set small against
the total.

**`CheckoutForm`** is split into Contact and Delivery in Shopify's field order —
country first, since it routes the courier and changes the fields under it —
and its action row is Shopify's: the way back as a quiet link on the left, the
way forward as the only button on the right. The shipping step gained the
review block Shopify shows above the method choice ("Contact … Change",
"Ship to … Change"), which is the step's only reassurance that it is quoting
for the right address.

**The Shipping row never shows a number.** It says "Calculated at the next step",
then "Yango · quoted at payment". The real figure comes from the courier quote
at checkout-session creation, which is not built, and putting a guess in the
Total is how someone ends up surprised at the payment screen. Shopify shows
"Calculated at next step" for exactly this reason.

**The discount code field is inert by design**, following the same shape as the
payment step and the account pages: it waits ~600ms and then explains that there
is no discounts endpoint, rather than firing a request that would 404. It is in
because a Shopify checkout without one is not recognisable — but it is the
third inert control on this page, so if that starts to feel like too much dead
UI, this is the one to drop.

**A layout note worth keeping.** The tinted column stretches to the footer via
`flex-1` the whole way up from `layouts/checkout`, not `min-h-full`: a
percentage height against a flex-sized ancestor does not reliably resolve, and
the first attempt left the tint stopping mid-page on the short payment step.

**Verified** at 1440 and 390 across all three steps, with a seeded cart.

### 27 August 2026 — product detail: panel width and price treatment

**The purchase panel is wider.** It was `md:340 / lg:384`; it is now
`md:340 / lg:400 / xl:440`. `md` is untouched deliberately — at 768 the row is
already close to an even split (340 panel against a 324 gallery), and widening
there would have squeezed the main image to about 210px. The extra room goes
where there is room to give: 440px at 1440 against 384px before, which is what
makes the description and the fit/model rows read as paragraphs rather than as
a narrow column.

**Discounted prices read as one price and one qualifier now**, not two
competing figures. `PriceDisplay` used to render the was-price *first*, at the
same size as the live price, faded to 50% opacity — so the eye landed on the
crossed-out number and had to work out which of two equally sized figures it
was actually paying.

It now leads with the live price, which turns **`sale` red** when it is a
discount, followed by the was-price at `0.8em` in muted grey with a 1px rule.
Three notes on that:

- `sale` (`#D0021B`) is what `tailwind.config.ts` documents the token for —
  "the Sale nav item **and sale pricing**" — and it is what the product card's
  own discount chip already uses. The price was the one place not honouring it.
- `0.8em`, not a fixed size, so it scales with whatever type the parent sets:
  12px on a card, 24px in the purchase panel, without a second set of values.
- `items-baseline` keeps the two on one line despite the size gap.

`ProductPurchasePanel`'s `[&_s]:opacity-50` override is gone — that is the
component's job now, and an arbitrary variant reaching into another component's
markup was the wrong lever.

Every consumer inherits this: the product card, the cart drawer and line items,
the checkout summary and the payment step.

**Not changed, and worth knowing:** the size row still wraps to an orphan on a
product with nine sizes (eight then one). It wrapped before too — at 384px it
split 7/2 — so this is not a regression, and the fix would be shrinking the
46×44 box the mockup specifies. Left alone.

### 27 August 2026 — the footer cut back to the mockup

Four columns of eighteen links became the approved mockup's two: **Shop** (Best
Sellers, Sandals, Ahenema, Bookings) and **House** (Stories, About, Shipping &
Returns, Privacy Policy), with the brand column and the newsletter either side
on the mockup's `1.4fr 1fr 1fr 1.4fr` tracks. The seven-item legal row is gone.

What came out and why:

- **Facebook and Twitter pointed at `/`.** Placeholders for accounts that are
  not modelled anywhere. Only Instagram is, and it moved to the social row
  beside the newsletter where the mockup puts it, next to WhatsApp.
- **Two identical "Sitemap" links**, both resolving to `/sitemap.xml`. That was
  **open issue #18** — removing both closes it.
- **Log In / Sign Up** — reachable from the header's account icon, which is
  where people look, and both pages are inert until customer auth exists.
- **The Company column** duplicated About's own section nav (About,
  Environmental Initiatives, Factories), which is now one merged page anyway.

**The address is Haatso, not the mockup's "Osu."** Haatso is what the brand
guidelines give, and `/stores` deliberately publishes no street address because
inventing one is worse than omitting it. It links to `/stores`, which also keeps
that page reachable now the Connect column is gone.

**Height.** With four links a column the band read as a strip stuck to the
bottom of the page, so its vertical rhythm now matches `.section-y`
(12 / 16 / 90) — the same ladder every full-width section above it sits on.
Measured: 387px at 1440, against roughly 400px in the mockup.

**Seven routes lost their only inbound link** and are now reachable by URL and
sitemap only: `/gift-cards`, `/international`, `/accessibility`, `/affiliates`,
`/legal/do-not-sell`, `/legal/supply-chain`, `/legal/vendor-code`. Three of
those are placeholder-by-design (gift cards and affiliates announce programmes
that do not exist; the three legal drafts are unreviewed — issue #14). The ones
worth a second look are **`/accessibility`** and **`/international`**, which are
real content. Nothing else was orphaned: `/stores` has the address link,
`/careers` is a card in About's More to Explore, and `/legal/terms` is linked
from the register page's consent line.

### 27 August 2026 — Sustainability merged into About

`/sustainability` no longer exists. About and Sustainability were telling one
story across two routes, so they are now one page with the section nav moving
between the parts of it — which is what that tab row was always for. Before the
merge, four of its seven tabs left the page entirely.

`/sustainability` is a **301** to `/about#sustainability` (`nuxt.config.ts`),
not a 302: the old URL was indexable and linked from the footer, the home page
and the About tab row, so its ranking should transfer rather than be split.
Every link that pointed at it — footer "Environmental Initiatives", the home
editorial pair and sustainability banner — now points at the anchor.

**Page order** is About's own story first (hero → CMS statement → Our Factories
→ Our Quality → Our Prices), then everything that came across from
Sustainability (mission → slogan ticker → Our Progress → The Latest), then More
to Explore and the social CTA.

**Components moved** from `components/sustainability/` into `components/about/`,
so the auto-import prefix matches the page they serve: `ArticleGrid` →
`AboutStoriesGrid`, plus `AboutProgressGrid`, `AboutSloganTicker`,
`AboutSocialCta`. The directory is gone.

**Two things did not come across verbatim:**

- The old masthead's `Gold Coast Tokota` wordmark at `display-brand`. A page has
  one masthead and About already has one; a second brand-sized wordmark two
  thirds of the way down read as the start of a different page. Its mission copy
  ("We're on a mission to clean up a dirty industry") survives as the
  sustainability section's heading. **This retires open issue #9**, which was
  about that token's very airy leading at the mobile floor.
- "The Latest" was two rows of six with a "Load More Articles" button paging
  through the programme feed. On a merged page that is a second, filtered copy
  of `/blog` — and `/blog` gained its own category filter earlier the same day.
  It is one row of three with a link to `/blog?category=Sustainability`.

**New: `AboutSustainabilitySection.vue`** carries the mission heading and, under
it, the **mission and vision statements verbatim from the brand guidelines**.
Those had no home anywhere on the storefront before, and the merged page is
where a reader is already asking what the company is for.

**An anchor changed.** The "Designed to last" feature section carried
`id="sustainability"` — a leftover that would now collide with the real
sustainability block. It is `id="quality"`. Nothing linked to the old one.

**The section nav is six tabs**, trimmed at the customer's request: About · Our
Workshop · Designed to Last · Sustainability · The Latest · Partnerships.
Removed: Radical Transparency, Our Progress, Our Carbon Commitment, Annual
Impact Report. "Cleaner Manufacturing" and "Workshop" merged into **Our
Workshop** — they pointed at the same subject from two directions, and booking
is a top-level header item, so nothing is unreachable.

The sections the first two named are **still on the page** and still have their
anchors (`#prices`, `#progress`) — a section nav is a shortcut list, not a table
of contents. If the intent was to remove those sections too, say so; note that
`#prices` is the one carrying the Everlane price-breakdown bitmap (issue #2).

`placeholder: true` now has **no users left** in `utils/navigation.ts` — the
Annual Impact Report was the last one.

### 27 August 2026 — the approved "Template B" design pass

The customer reviewed a second design mockup (`Gold Coast Tokota.html` at the
repo root — a self-contained Design Canvas bundle) and chose **variant B**. That
file's A|B|C toggle only swaps the *home hero*; everything else in it — the gold
accent, the announcement bar, the product cards, the product gallery, the
bookings flow, the footer, the WhatsApp handoff — is shared across all three. So
"Template B" means that design language, with the split hero.

**It is a layer on the existing design, not a replacement.** The customer was
explicit that the app's current look should stay. Confirmed before any code was
written:

| Decision | Choice |
|---|---|
| Typography | **Unchanged.** No Cormorant Garamond, no Work Sans, no webfont. The mockup's serif was declined; the Helvetica Neue stack and the fluid display ladder stand. |
| Gold | Brand-PDF `#D4AF37` as the named token, with the mockup's `#8A6A1C` / `#E8D9AD` as the readable text tints. |
| Header | Dark chrome treatment, **both nav rows and the mega menus kept**. |
| Announcement bar | Rotating, but seeded with brand-safe copy and made admin-editable. |
| Stories | The article page simplified; filtering added to the index rather than removed. |
| WhatsApp | Product page, product card, cart drawer, and the existing checkout one. |

**Design tokens** (`frontend/tailwind.config.ts`). Four new colours, annotated
as a separate block because they do *not* come from the Figma file the rest of
the palette was transcribed from: `gold` `#D4AF37`, `gold-deep` `#8A6A1C` (gold
as text on light), `gold-soft` `#E8D9AD` (gold as text on dark), `chrome`
`#111111` (the header/footer ground — not a redefinition of `ink`, which stays
pure black and which the whole app leans on). Also `sale-on-dark` `#FF6B7A`:
`sale` measures about 2.2:1 against `chrome`, so the header's Sale item needed
its own value rather than a low-contrast exception.

`main.css` gains `.chrome-dark` / `.on-light`. The base `:focus-visible` ring is
graphite and is invisible on the new dark chrome; `.chrome-dark` flips it white,
and `.on-light` flips it back inside the light panels nested in it (mega menu,
search band, mobile accordion).

**Header** (`Header.vue`, new `AnnouncementBar.vue`, `CurrencyToggle.vue`,
`utils/navigation.ts`). Dark ground, white logo, gold cart bubble.

The announcement strip rotates a list of messages with a cross-fade, sourced
from the new admin-editable `SiteSetting.announcements`, and carries a **second
line** — support hours plus a WhatsApp link. The hours are the ones published in
the brand guidelines and sit in a constant with that noted; unlike the rotating
line they are a service fact, not a commercial claim. The link is hidden below
`sm`, where the floating WhatsApp button is already on screen.

Both lines are centred **against the bar**, not against the space left over
beside the flag and currency cluster. From `sm` the row is the same
`grid-cols-[1fr_auto_1fr]` the logo row uses: two equal flanks, content in the
middle. Below `sm` the flank collapses and the marquee takes the width — going
back to absolute positioning for the cluster is what caused the 41px overlap in
closed issue #1.

**The nav items are the mockup's.** Row 2 is now Shop · Bookings · Stories ·
About · Sustainability; row 3 is Best Sellers · Sandals · Ahenema · Sale. That
retires the seven department placeholders (Mens, Womens, Kids, New Arrivals,
Best-Sellers, Merchandise, Custom Shoes) — they filtered on `?category=`, a
`departments` field only the design catalogue carries and the API has never
returned, so every one of those tabs would have shown the whole catalogue on
real data. `?type=` is a facet the shop genuinely filters, and it is verified:
`?type=sandals` → 1 product, `?type=slippers` → 3, unfiltered → 6.

The mega menus are kept, as agreed, but their contents were rebuilt for the same
reason — every link used to point at `?collection=gift-guide` and friends, which
nothing filters on, so the panel looked complete while every link in it silently
returned the unfiltered catalogue. They now use `type` / `sort` / `sale` only,
which is why the `MegaMenu.placeholder` flag could be deleted outright.

`Shop` stays in row 2 even though the mockup has no plain "Shop" item: row 3
only offers filtered entries, and dropping the one unfiltered way into the
catalogue would be a usability regression rather than a design decision. `Sale`
stays in row 3 for the mirror-image reason — sale pricing is fully built, and
the `sale` token exists for that one item.

Renaming `News & Events` to `Stories` in the nav made the page it opens
disagree with it, so `/blog`'s heading and SEO title, and the home carousel's
heading, moved to "Stories" too. The currency control is the mockup's **GHS|USD
segmented pair** — `CurrencyToggle.vue` already implemented that shape and was
sitting unused, so it was restyled and adopted rather than a third toggle being
written. The old single button showed only the *current* currency, so a visitor
could not see the other one existed without clicking.

Structure is untouched: three rows, mega menus, mobile drawer, search panel,
country flag, the hover-close timing, all of it. Only the surface changed. The
`sm`-and-below marquee stays — it was a measured fix for a real 41px overlap
(closed issue #1), not decoration.

**This closes issue #17.** The bar used to say "Sign Up For Texts" and link to
an email form. That copy is gone.

**Footer** (`Footer.vue`, `NewsletterForm.vue`). Moved to the chrome ground with
the mockup's arrangement: brand column (white logo, one-line description,
contact), the four existing link sets beside it, and the newsletter as an inline
bordered field with a gold "Join" (`NewsletterForm` gained a `tone` prop). Every
existing link set was kept — they are real routes the mockup's two columns do
not cover. Bottom bar behind a hairline, copyright left, domain right.

**Product card** (`ProductCard.vue`, new `SizeSelector.vue`). The big one. It
now carries a hover cross-fade to a second image, a stock badge driven by
`merchandising_badge` (which the API already returned and nothing rendered), the
**size picker**, an Add to cart, and an Order-on-WhatsApp button.

`SizeSelector.vue` is shared with the detail panel, which had its own inline
copy. Three states, and the third is the point: a size that is made but not
currently sellable is *drawn*, struck through with a diagonal rule, not hidden —
so a customer can see the product runs in their size and ask about a restock
instead of concluding it was never made for them.

New `composables/useAddToCart.ts` — the card and the detail page now both add to
the cart, and the synthetic `inventoryItemId` has to match between them or the
same pair added from the grid and from the detail page would sit in the basket
as two separate lines.

**Product detail** (`ProductGallery.vue`, `ProductPurchasePanel.vue`). The
gallery is the mockup's thumbnail rail — a column of 4:5 thumbs beside one large
4:5 frame, active thumb outlined (the hover preview of the next shot was removed
8 Oct). It replaces a
flat 2-up grid that put every photo on screen at half width each. Below `sm` the
rail is a horizontal row. The panel keeps everything it had (colour swatches,
service promises, description, fit, the phone-only sticky CTA) and gains the
`{Collection} Collection` eyebrow and the "Prefer to order via WhatsApp?" button.

**Cart drawer.** A whole-basket WhatsApp handoff beside Checkout, composing every
line into one message. Not in the mockup — the mockup can only hand off a single
product — but it is what a customer with three pairs in the basket actually
needs. Quoted in cedis regardless of display currency, because the conversation
ends in a real order and USD on the storefront is a derived display figure.

**Bookings** — rebuilt, and this fixes three defects, not just the styling.
`BookingCalendar.vue` is gone (it was named for a calendar it never had) and is
replaced by `SessionPicker.vue`, the mockup's selectable session cards with
green "N spots left" / red "Full" capacity chips.

- `GET /workshop-sessions` **had never been called from the frontend** — the form
  passed a hardcoded `[]`, so the list was always empty no matter what was seeded.
  It is wired now.
- The old prop type expected `booked_count`; the API returns `remaining_capacity`.
  Capacity would have rendered `NaN` the moment real sessions arrived.
- **Both forms would have failed validation on every submit.** They sent `name`,
  `email` and `phone` at the top level and `details.measurements` /
  `details.pickup_or_delivery`; `StoreBookingRequest` validates contact details
  *inside* `details`, and expects `details.size`, `details.foot_length` and
  `details.fulfilment`. The forms now match the request — which also means the
  DIY form finally has the EU-size and foot-length inputs the mockup designs.
- `attendee_count` and `pickup_or_delivery` both sat in form state with no UI
  control, submitted as silent defaults. Both are now rendered.
- `WaitlistBanner` emitted a `joinWaitlist` event nothing listened for, so the
  button was inert. It is an explanatory panel now: the backend already files a
  booking as `waitlisted` when capacity is gone, so joining the waitlist *is*
  submitting the form, and the submit button relabels itself to say so.
- Both submits gained loading and error states; neither had any.

**Stories.** `/blog` was already the plain grid the mockup shows — the
complexity was in the article. `BlogPost.vue` replaces a 691px full-bleed hero
with a gradient scrim, a 14px solid rule and a floating share rail 148px from
the lede with one narrow centred column: meta line, title, 16:9 cover, body. The
prose scale came down from 24px to 20px at 1440 to suit the narrower measure.
The "Shop Our Products" grid is gone from `/blog/[slug]` — it rendered four
unrelated design-catalogue products and was the heaviest block on the page. The
related-posts rail now actually matches on category, and says "Related stories"
rather than "More Stories". Per the customer's steer, filtering was *added* to
the index: category chips with the state in the URL, the way `/shop` does facets.

**Three enabling fixes**, without which the above would have been broken or
misleading:

1. **Per-size stock from the API.** `ProductResource` returned no `sizes` and no
   `size_availability`; the data was in `inventory_items.variant_attributes` but
   only ever aggregated into an `in_stock` boolean. `Product` gained
   `size_availability` and `sizes` accessors and the resource exposes both.
   Without this the size pickers would have gone blank the day real products
   landed.
2. **The FX rate was never fetched.** Nothing in the frontend called
   `GET /fx-rate`, so `fxRate` stayed `0` and **every USD price rendered as
   `$0`** the moment anyone used the currency toggle. New `plugins/fx-rate.ts`
   fetches it; `currency.displayCurrency` falls back to GHS when no rate is
   available, so a missing rate now shows cedis rather than a confident wrong
   number. `PriceDisplay` and `TransparentPricing` both use it.
3. **The currency choice now persists** in a `gct_currency` cookie, same pattern
   as the cart. It still does *not* infer a currency from the visitor's country —
   that is the commercial decision still sitting open below.

**What was deliberately not carried over from the mockup:** its A|B|C home-layout
switcher, its 2|3|4|6 column-count buttons on the shop toolbar, its hardcoded
`rate: 0.08`, its placeholder session dates, and its invented sub-collections.

**Not done, and why:** `ProductPurchasePanel` still does not receive `liveStock`.
The plan called for wiring it, but `useInventoryPolling` targets
`/products/{id}/stock`, which does not exist in `routes/api.php` — passing it
would 404 on a timer. The panel reads `size_availability` from the product
payload instead, which is now real. Wire the polling when the endpoint lands.

**Verified:** `npm run build` clean (the six postcss lexical warnings are
pre-existing — same count before and after). `npm run check:responsive` reports
no horizontal overflow and no sub-44px tap targets. Dev server walked across
`/`, `/shop`, `/shop/[slug]`, `/booking`, `/blog`, `/blog/[slug]`, `/checkout`,
`/about` — all 200, no new router warnings (the two `/sitemap.xml` ones are
issue #18, still open). **The backend changes are syntax-checked only**: there is
no local `.env` or Postgres in this working copy, so the migration and seeder
have not been run. Do that first.

### 26 August 2026 — the 22 missing storefront routes

The header and footer linked to 22 routes that did not exist. Every one logged a
router warning in dev and would have 404'd in production, and five of them
(`/size-guide`, `/contact`, `/returns`, `/shipping`, `/community/submit`) sit on
the live product-detail and home pages rather than in a footer corner. All 22 now
resolve, plus `/checkout` and `/order-confirmation/[id]` are built out.

**Two things this file used to say that were wrong, now corrected above:** the
backend is much further along than "almost nothing exists yet" (see the status
table), and the missing-routes list omitted `/account`, `/size-guide`,
`/contact`, `/returns`, `/shipping` and `/community/submit`.

**New pages — 17 files, 22 routes**

- **Account (5)** — `/account` (hub + guest order lookup), `/account/login`,
  `/account/register`, `/account/orders`, `/account/settings`.
- **Legal (5)** and **Help (3+1)** — one shared `[slug]` template each, plus the
  `/help` hub. `/accessibility` is a thin wrapper on the same template.
- **Company + commerce (8)** — `/careers`, `/international`, `/affiliates`,
  `/stores`, `/gift-cards`, `/size-guide`, `/contact`, `/community/submit`.

**The split rule, worth knowing before you add a page:** prose owned by a lawyer
or a support lead goes through the CMS `[slug]` template
(`components/content/PolicyArticle.vue`); anything with structured UI — a table,
grid, form or directory — gets its own `.vue` file. That is why `/help` itself is
bespoke: it is a directory of topics, not an article.

**Inert by design — now a named convention, not a one-off.** `admin/pages/login.vue`
established it; customer sign-in, sign-up, gift-card redemption, order lookup,
photo submission and the checkout payment step all follow it now. The shape is:
one function, a ~600ms simulated wait so the loading state is real, a
`<CommonInlineNotice>` naming the endpoint that does not exist, and a header
comment listing exactly what to change when it does. **No `$fetch` in any of
them** — verify with the Network tab before you call one of these done.

`composables/useAuth.ts` exports `AUTH_ENABLED = false`. Grep it to find
everything that changes when customer auth goes live. No route middleware is
registered, deliberately: nothing can authenticate, so a guard would make
`/account/orders` and `/account/settings` permanently unreachable.

**Checkout** is a 3-step flow (Details → Delivery → Payment) with the summary as
a sticky rail from `md` and a collapsed disclosure below it. `CheckoutForm` now
has real validation and **an email field, which it did not have at all** —
that is where the receipt goes. `PaymentStep` was 10 lines and mounted nowhere;
it is now mounted and shows the currency-routed gateway. A "Continue on WhatsApp"
CTA sits alongside, because that is the one route that completes an order today.

**Order confirmation** was 16 lines on raw `text-2xl` with `(order as any)` casts
and no `.catch()` — a failed fetch threw, and this app has no `error.vue`, so
that was a blank page on an SPA route. It now renders all six fields Feature 4
requires (number, items, total, currency, FX rate applied, delivery method) from
a typed `ApiOrder`, has loading / found / unavailable states, and polls while
status is `pending` to handle the webhook-race edge case Feature 4 calls out.

**Backend: `pages.is_draft`.** Seeding placeholder legal copy would otherwise have
*suppressed* the draft banner — the fetch would succeed, `.catch()` would never
fire, and the site would publish unreviewed policy text with no warning. The
column defaults to `true`, `PageResource` exposes it, and `usePageContent` is the
single place the draft decision is made. New `PageSeeder` seeds 10 flat slugs
(`privacy`, not `legal/privacy` — the URL prefix is frontend IA) with null bodies,
so the owner writes the real text in admin.

**Dead links fixed**

- `/#newsletter` — the header linked to an id that existed nowhere. `Footer.vue`'s
  newsletter wrapper now carries `id="newsletter"`, and the header links use
  `:to="{ hash }"` so a reader is scrolled to it instead of sent to the home page.
- `/about#dei` — that anchor never existed. Repointed to `/careers#dei`, which is
  a real section on a real page. **Open decision:** if the brand wants DEI copy on
  About instead, that needs brand-written text, not a code change.
- `/blog/holiday-gift-picks` — slug was in no fallback set, so the home tile 404'd
  with the API down. Added to `DESIGN_POSTS` as listing metadata only (title and
  artwork transcribed from `EditorialPair.vue`, not invented), so the article page
  renders its honest "not published in full yet" state.
- `/shop/the-original-ahenema` — same problem, but adding the product would mean
  inventing a price and stock, and repointing would misattribute a real customer's
  review. The link now renders as plain text unless the slug resolves, and lights
  up on its own when the SKU exists.
- `/returns` and `/shipping` — the PDP used these while the footer used
  `/help/*`. `/help/*` is canonical; the short URLs are 301s so printed inserts
  keep working.

**Housekeeping** — `/account/**` is `ssr: false` and carries `X-Robots-Tag` as an
HTTP header, because a `noindex` meta tag on an SPA route only appears after
hydration and a non-JS crawler never sees it. `robots.txt` disallowed nothing and
now disallows the three private paths. The sitemap had no config at all, so it
was publishing `/account` and `/checkout`; it now excludes them and picks up the
`[slug]` articles from `server/api/__sitemap__/urls.ts`. `check-responsive.mjs`
went from 9 routes to 28 — it also takes `ROUTES=/one,/two` now, because the full
sweep is a few minutes.

~~**Still to do here:** blog posts and products are missing from the sitemap.~~
Done 22 Oct.

---

### 24 August 2026 — all three dev servers start clean

Three separate startup failures, none of them code bugs. Fixed in one pass.

**`frontend/` and `admin/`: missing `@phosphor-icons/vue`.** Both apps died on
`Failed to resolve import "@phosphor-icons/vue"` — 14 components in `frontend/`,
plus `pages/index.vue` and `components/ui/MetricCard.vue` in `admin/`. The
package was declared at `^2.2.1` in both `package.json` files *and* present in
both `package-lock.json` files; it was simply absent from `node_modules/`. An
incomplete install, nothing more. `npm install` in each app fixed it (3 new
packages in `frontend/`, 50 in `admin/`). **No source file was touched** — every
import was already correct.

Verified after install: storefront `/`, `/shop`, `/about`, `/booking` all 200
with icons rendering; admin `/`, `/login`, `/products`, `/orders` all 200, zero
errors in either startup log.

> If you hit this on a fresh clone, run `npm install` in **all three** app
> directories before anything else. `backend/` needs `composer install`, not npm.

**`backend/`: `npm run dev` no longer pretends to be a Vite app**

`cd backend && npm run dev` failed with `sh: vite: command not found`. The cause
was stock Laravel scaffolding, not a broken install: `backend/package.json`
shipped the default `"dev": "vite"` script plus Vite/Tailwind devDependencies,
but this backend is a **headless API** — the only `@vite(...)` reference in the
whole app is the untouched `resources/views/welcome.blade.php`, and
`node_modules/` was never installed there. Nothing built, nothing needed to.

`backend/package.json` now has no devDependencies, and its scripts point at the
real dev server:

- `npm run dev` → `php artisan serve` (port 8000)
- `npm run build` → prints "headless API, nothing to build" and exits 0, so a CI
  step that blindly runs `npm run build` per package does not fail

Verified: `php artisan serve` comes up and `GET /api/v1/site-settings` returns
200 (PHP 8.5.6 / Laravel 12.64.0).

**Left alone deliberately:** `backend/vite.config.js`, `resources/css/app.css`,
`resources/js/*` and the `GET /` route returning `welcome.blade.php`. That route
throws a Vite-manifest exception if you hit `http://localhost:8000/` in a
browser — it did so before this change too, since no build ever ran. Harmless
for an API, but if it bothers anyone, make `/` return a small JSON identity
response and delete the four leftover asset files.

---

### 21 August 2026 — admin dashboard rebuilt

The admin app was a scaffold: 30 files, every page under 30 lines, `pages/index.vue`
a bare `<h1>Dashboard</h1>`, `pages/login.vue` with no form, `tailwind.config.ts`
with `colors: {}`, and `main.css` holding three `@tailwind` lines. It is now a
working dashboard of **36 routes**, built against the Dashboard UI Kit
(Figma `c11bIgiFJmUEcpOR2J9FYL`) in Gold Coast Tokota's identity.

#### One CSS file owns colour, and dark mode costs nothing

`admin/assets/css/main.css` declares every colour once as a space-separated RGB
triple; `.dark` redefines **only those same variable names**. `tailwind.config.ts`
exposes them as `rgb(var(--x) / <alpha-value>)`, which is what makes
`bg-accent/10` work against a custom property — without the alpha placeholder,
opacity utilities silently no-op.

The result is worth stating plainly: **the compiled CSS contains zero
`dark:`-scoped colour utilities.** The whole theme is one variable swap. Verified
against the build output, not asserted.

Palette is the brand PDF's — Gold Coast Gold `#D4AF37`, Craft Brown `#7A5A3A`,
Sustainability Green `#2F6F4F`, Warm Sand `#EADFC8` — over the storefront's
existing neutral ramp, so the two apps stay one design system per README
"Styling Requirements". Type is a **dense fixed scale** (`text-metric-lg` →
`text-micro`), deliberately not the storefront's fluid display tier: a 1440px
table and a 2560px table want the same 14px row.

Theme is light / dark / **system**, cookie-persisted, tracking the OS live via
`matchMedia`, with an inline boot script in `nuxt.config.ts` so a dark-mode
reload does not flash white. No `@nuxtjs/color-mode` dependency.

#### The data layer, because the admin API does not exist

`backend/routes/api.php` still defines two public routes. All seven `/admin/*`
calls the old scaffold made returned 404, and the rebuild needs ~21.

`composables/useAdminApi.ts` tries the real endpoint, unwraps the
`{ data, meta, errors }` envelope, and falls back to bundled fixtures on
404/unreachable. `NUXT_PUBLIC_ADMIN_DATA` forces `live` or `fixtures`; default is
`auto`. **As each endpoint lands, its screen starts showing real data with no
code change.** The fallback is never silent — a "Demo data" chip sits in the
header whenever fixtures are serving.

Fixtures are seeded from the brand PDF rather than lorem ipsum, because a
dashboard full of "Sample Product" teaches an operator nothing: the real staff
roster, the six real workshops with their actual capacities, the four policy
pages with published copy, and ten WhatsApp threads that are scenarios this
business handles. All deterministic (xorshift32 from a fixed seed) against a
fixed `NOW`, so screenshots are stable and "2 hours ago" stays 2 hours ago.

#### Four role tiers, and interns expire

README and the `admin_users` enum say two tiers. The brand PDF's "Admin and Staff
User Roles" table names three. The business asked for a fourth — `intern`, whose
access is **time-boxed and extendable**.

`utils/permissions.ts` holds a 38-capability map; templates ask
`can('orders.refund')`, never `role === 'admin'`. That is why adding the fourth
tier was one table entry instead of a codebase sweep. A lapsed intern keeps its
role label but is filtered down to `.view` capabilities, with a countdown banner
and an **Extend access** action on `/team` (+7/+30/custom). Extending a *lapsed*
account runs from today, not from the old expiry — getting that wrong silently is
how someone stays locked out after being told they were extended.

The profile modal carries a **"View as"** switcher through all four tiers. It
exists because permission gating is otherwise unreviewable with no login and one
account. It only ever narrows the UI; it cannot widen server access.

Two design flaws the role testing exposed, both fixed:

- Gating `/` on `analytics.view` removed Overview from Staff and Intern sidebars
  while the page still rendered — reachable by URL, invisible in the nav. Split
  out `analytics.revenue`: everyone gets the operational dashboard, only Admins
  see the money.
- The mobile nav scrim sat at `z-50` above the sidebar at `z-40`, so every link
  in the drawer was unclickable. Z-ladder reordered and the ordering constraint
  documented in `tailwind.config.ts`.

#### Login is built and deliberately inactive

Full split-layout form — brand panel, validation, show-password, remember-me.
Submit runs the real loading state, then explains that the API endpoint has not
been built rather than throwing a 404. **No route middleware is registered
anywhere**, so every page stays reachable for review. When Feature 9 lands, the
submit body becomes a `sanctum/csrf-cookie` call plus a POST and nothing else
changes.

#### Screens

Shell (sidebar / header / right rail / `⌘K` palette) transcribed from Figma node
`10:2521` — 212px, 8px item padding at 12px radius, 20px icons, collapsing to the
68px icon rail the Calendar frame shows, and an off-canvas drawer below `lg`.

| Figma frame | Route |
|---|---|
| Dashboard `1:24956` | `/` — tiles, two-series revenue chart, traffic panels |
| — | `/analytics` — order-derived sales reporting, GA4-independent |
| Products `10:3761` | `/products`, `/inventory`, `/customers`, `/newsletter` |
| Deals `19:945` | `/orders/board` — fulfilment kanban, per-column totals |
| Calendar `14:6138` | `/bookings/calendar` |
| Blog `26:1297` | `/blog/[id]` — Tiptap editor, 0/8000 counter, SEO rail |
| Team `23:1972` | `/team` |
| Chats `29:8158` | `/inbox` |

`/analytics` is built on order records rather than GA4 on purpose: README
Feature 11 requires dashboard figures to stay accurate when a customer blocks
the tracking script, so revenue, order counts and the currency split are
computed server-side and only the traffic panels come from the analytics feed.
The page labels which is which, because an operator needs to know which numbers
survive an ad-blocker.

Charts are hand-rolled inline SVG (`components/charts/`) rather than a library:
the kit's charts are flat and hairline, so a catmull-rom path does in fifty lines
what would otherwise cost ~150KB — and the strokes are theme tokens, so dark mode
needs no configuration.

Things the PDF specifies that README does not, now modelled: the **six workshop
types** with their own recurrence/duration/capacity (a session is an instance of
one, which is what lets the owner schedule another Sip & Paint without re-entering
that it seats 20); the **DIY turnaround matrix** of five order types, replacing
README's single `diy_turnaround_estimate` string; the **four policy pages**
alongside `about` as one `Page` resource; and Ghanaian **payment methods**
(MTN MoMo, Telecel Cash, AirtelTigo Money).

#### The WhatsApp inbox is a simulation, and says so on every screen

**Scope deviation worth a decision.** README Feature 6 scopes WhatsApp as a deep
link only — `wa.me/<number>`, explicitly "no API integration required". A two-way
inbox needs the Business Cloud API, a verified WABA, approved templates and a
webhook receiver on the Laravel side. None of that exists or has been costed.

So `/inbox` is built against the real Cloud API's shape — message direction,
delivery receipts, the **24-hour free-form reply window**, template approval
states — and served entirely from fixtures. A non-dismissible banner reads
*"Simulated — the WhatsApp Business Cloud API is not connected."* Sending appends
locally and stamps the message `simulated`. `/settings/whatsapp` holds the real
config shape (phone number ID, WABA ID, webhook URL, verify token) disabled, so
wiring it later is mechanical.

The deep link itself is real and owner-editable on that same page. Note it warns
that the number on file (`+233 25 753 4297`) came from the PDF annotated
"update with official number" — worth confirming before launch, since a wrong
number silently breaks the main ordering channel.

#### Dependencies and removals

Added `@phosphor-icons/vue` (already a `frontend/` dependency, so no new vendor)
and `@tiptap/vue-3` + `starter-kit` (the old `PageEditor.vue` was a `<textarea>`
labelled "Rich text editor", which the CMS acceptance criteria cannot be met
with). `npm audit` reports 7 vulnerabilities — all pre-existing in Nuxt's own
tree, none from these.

Removed all ten root-level scaffold components (`DataTable`, `StatusBadge`,
`MetricCard`, …) once nothing referenced them; superseded by `components/ui/`.
`pages/about.vue` is superseded by `/pages/about`.

**Routing bug fixed:** `pages/orders.vue` alongside `pages/orders/` makes the
former a *parent* route needing `<NuxtPage/>`, so `/orders/board` rendered the
orders list under a "Fulfilment" breadcrumb. Seven such pairs converted to
`index.vue`.

#### Accessibility pass — measured, not eyeballed

Three real defects, all found by measuring rather than looking:

- **Secondary text failed WCAG AA.** `--fg-faint` was `#A3A3A3`, which is
  **2.5:1 on white** against a 4.5 requirement — and that tier carries
  timestamps, stock counts and form hints across every screen, so it is content,
  not decoration. The Figma kit renders it as `rgba(28,28,28,0.4)`, which has
  the same problem. Both foreground ramps were rebuilt contrast-first: light is
  now 13.6 / 8.6 / 6.4 / 4.8, dark 15.7 / 10.5 / 7.1 / 5.3 — four
  distinguishable steps that all clear AA. `--warning` was darkened for the
  same reason. A checker samples every text node on eight routes in both
  themes, resolves the true painted background by walking ancestors, and
  applies the large-text exemption; it reports **0 failures**.

- **Chart colours failed on white, and the donut was unreadable.** Brand gold
  `#D4AF37` is **2.1:1 on white** — under the 3:1 WCAG 1.4.11 wants for
  graphical objects — and sand and grey failed too. Worse for a donut: gold,
  sand and brown are all warm yellows, so adjacent slices merged into one
  smear. The series ramp is now hue-separated (gold, green, terracotta, slate,
  brown, stone), tuned to a different luminance per theme so the same series
  keeps its identity when the theme flips. Verified: every colour ≥3:1 on its
  own ground, and the closest pair is **ΔE 21 in CIELAB**, well above the ~10
  where two fills stop being distinguishable. The donut also gained a hairline
  gap between segments, so colour is not the only thing carrying the boundary.

- **`.sr-only` inside a scrolling table broke the page layout.** The permission
  matrix put visually-hidden "allowed"/"not allowed" text in each cell.
  Tailwind's `.sr-only` is `position: absolute`, so that text escaped the
  horizontal scroll container and extended the **document's** scroll region —
  the whole page gained 139px of sideways scroll at 390px. The state moved to
  the cell's `aria-label`, which reads identically to a screen reader and
  occupies no layout. The trap is documented next to the table primitives in
  `main.css`.

A keyboard pass over Overview, Products and the blog editor confirms every tab
stop is reachable with a visible focus ring, the profile dialog moves focus in,
traps it, closes on Escape and restores focus to its trigger, and the command
palette is fully operable by keyboard. Collapsed-sidebar icons carry real
tooltips shown on focus as well as hover, rather than a bare `title`.

#### Two bugs the verification found that reading would not have

Pointed the app at a stub API serving `site-settings` live and 404ing the rest:
**every live field arrived `undefined`.** Laravel API Resources emit snake_case
(`PageResource` and `SiteSettingResource`, the two that exist, both do); the
TypeScript models are camelCase. `useAdminApi` now normalises response keys in
one place, so the models stay idiomatic and the call sites do not have to
remember. Found before the real endpoints landed rather than after.

And the Playwright sweep caught **no `<h1>` on all eight settings routes**.
Nuxt de-duplicates repeated path segments, so `components/settings/SettingsShell.vue`
auto-imports as `<SettingsShell>`, not `<SettingsSettingsShell>`. The tag was
unresolved, so Vue rendered it as an unknown element — slot content appeared,
the shell's heading and section nav silently did not. Renamed to
`components/settings/Shell.vue` so directory + filename compose unambiguously,
and the sweep now asserts the settings nav is present, not just that the page
loaded.

#### Verified

`tsc --noEmit` clean (proved to cover the new files by planting a deliberate
error first), `npm run build` clean, and a Playwright sweep of all 36 routes ×
both themes asserting no page errors, an `<h1>` present, the correct themed body
background, and no horizontal overflow. Interactions checked in a browser:
drawer, `⌘K` palette, theme cycle + persistence, 68px sidebar collapse, and the
role switcher changing the nav (Super Admin/Admin 14 entries · Staff 13 · Intern 12).

### 21 August 2026 (later)

#### Full responsive pass — a real breakpoint ladder, fluid type, 44px targets

The storefront was transcribed from a 1440px Figma frame and had never had a
responsive pass. One number explained most of it: **119 `lg:` classes, 18 `sm:`,
and zero `md:`, `xl:` or `2xl:`**. So 768–1023px (iPad portrait, a half-screen
laptop window) rendered the *phone* layout at tablet width, and 1024px flipped
everything at once into the 1440 design compressed into 1024 — 217px-wide
product cards still carrying 392px image heights, 244×508 gallery frames.

It is now **23 `sm:` / 71 `md:` / 66 `lg:` / 5 `xl:` / 2 `2xl:`**.

**Measure first.** `frontend/scripts/check-responsive.mjs` (`npm run
check:responsive`, needs a `npm run build` first) drives headless Chrome over
every route at ten widths from 320 to 2560 and asserts three things: the
document does not scroll sideways, no element's box passes the right edge, and
at ≤768px every control clears the 44px tap floor. It respects clipping
ancestors (a marquee inside `overflow-hidden` is not an overflow), the WCAG
2.5.5 inline-link exemption, and label-wrapped inputs. Baseline was **551
findings**; it is **0** now. `playwright-core` is the only new dependency — it
uses the system Chrome, so there is no browser download.

**What the script corrected in our own analysis:** the static audit predicted
five horizontal overflows at 320–375px. Measured, **four were wrong** — the
44-character footer legal link renders 243px against 280px available, and the
header row's min-content fits 320px. Only the announcement-bar collision was
real (the sign-up link overlapped the currency cluster by 41px). The other four
were hardened anyway as latent risks, but nothing was chasing a live bug.

- **Fluid display type.** Every display token in `tailwind.config.ts` is now
  `clamp(mobileMin, intercept + slope·vw, figmaMax)`, solved so each renders its
  **exact Figma pixel value at 1440px** (verified: 96/70/64/54/46/40/40/38/32/24)
  while scaling smoothly below. Line heights became unitless ratios. That
  retired every `text-x lg:text-y` pair — including a 32px→96px jump on the
  Sustainability masthead — and the hand-rolled `@media (min-width: 1024px)`
  block in `BlogPost.vue`. New `lede` token (16→24px) for hero subtitles.
- **Announcement bar** — the flag/currency cluster was `absolute`, so it
  reserved no width. It is a normal flex child now, and below `sm` the message
  runs through the new `components/common/Marquee.vue`, extracted from
  `SloganTicker` (which also had a real bug: one run was ~1540px, so the loop
  exposed blank space above that width — it now renders two copies per run).
  **Closes known issue #1.**
- **Tablet tier** — the desktop nav, mega menu, footer columns, About story
  splits, `EditorialPair`, `ValueProps`, testimonials, the shop sidebar and
  every grid now step at `md`. `ProgressGrid` and `RelatedPosts` hold exactly
  three items, so `sm:grid-cols-2` left a permanent orphan; both go 3-up at `md`.
- **Aspect ratios replace fixed image heights.** Nothing used `aspect-[]`; every
  image was a pixel height on a fluid width, so the crop changed at every
  viewport and was right only at 1440. `ProductGrid`'s skeleton was a flat
  `392px` that matched only `lg` and so *caused* the shift its comment claimed
  to prevent — it now shares the card's ratio.
- **Above 1440** — the shop listing and PDP had no `max-w` at all. Capped, along
  with a dozen sections, using the existing content+2×60px convention.
- **44px tap targets** — the cart ± steppers were **12×12px** (the padding was
  on the wrapper, not the buttons), carousel dots **7px**, footer links ~16px.
  All fixed by growing the *button* while the drawn dot/swatch keeps its size.
- **Interaction rebuilds** — `Modal.vue` had no max-height or scroll container,
  so content taller than the viewport was unreachable; the shop filter was an
  inline accordion pushing ~1000px above the grid and is now a proper sheet with
  a scrim, an active-filter count and a "Show N results" close; the PDP buy panel
  is sticky at `md`+ with a phone-only sticky add-to-cart (the inline CTA sits
  ~2000px down for a 4-image product); `FormField` was rebuilt on the design
  tokens at ≥44px with a textarea variant (DIY measurements were going into a
  single-line input).
- **New `composables/useBodyScrollLock.ts`** — reference-counted, and uses the
  `position: fixed` treatment because `body { overflow: hidden }` alone does not
  hold on iOS Safari. The cart drawer, nav drawer (which had no lock at all),
  modal and filter sheet all share it.
- **`useScrollRail` paging was wrong below `lg`.** It scrolled by one container
  width, which only tiles when slides are 25%/20%; elsewhere it landed mid-slide
  and the dots lit a page the user never scrolled to. It now measures real slide
  offsets, and a `MutationObserver` re-measures when an async post list resolves
  (a `ResizeObserver` does not fire when only `scrollWidth` changes).
- **z-index scale** documented in `layouts/default.vue`. The WhatsApp button was
  `z-50`, tying with the header and modal; it is `z-40`, has a real icon instead
  of the literal text "WA", respects `env(safe-area-inset-bottom)` (which needed
  `viewport-fit=cover` in `nuxt.config.ts`), and the footer reserves its corner.
  Layout switched to `min-h-dvh`.

#### `ValueProps` — the three home-page blocks were not centred on a phone

Follow-up to the pass above, reported by Kirk. `components/home/ValueProps.vue`
had `flex-col items-start` on its section. In a **column** flex container the
cross axis is horizontal, so `items-start` sized each of the three blocks to its
own content width and pinned it left; each block's inner `items-center` /
`text-center` then centred its contents *within itself*, which is why the three
icons drifted apart instead of lining up on the page.

Fixed with `items-stretch sm:items-start` — stretched, each block is full width
and its existing centring does the rest. From `sm` the row is horizontal, where
`items-start` correctly means top-aligned columns, so that behaviour is
unchanged.

Icon centre positions, before → after:

| viewport | before | after | page centre |
|---|---|---|---|
| 320px | 160 / 160 / 160 | 160 / 160 / 160 | 160 |
| 375px | **188 / 175 / 168** | 188 / 188 / 188 | 188 |
| 414px | **207 / 175 / 168** | 207 / 207 / 207 | 207 |
| 640px+ | unchanged (3-up row) | unchanged | — |

Worth knowing because it is easy to miss and easy to reintroduce: at 320px all
three blocks hit the container cap at 280px, so they already lined up. The
misalignment only appeared from ~360px, where the longest line ("Gold Coast
Tokota, E A Amartei, Haatso") still fitted but the shorter headings did not
stretch to match. **`npm run check:responsive` does not catch this** — nothing
overflows and no tap target is small; it is an alignment defect, which is
exactly the class of thing the script's docstring warns still needs a human eye.

#### One page gutter, one vertical rhythm — `.page-gutter` / `.section-y`

The blog article's related-stories grid ran flush to both viewport edges on
desktop and sat directly on the footer. The wrapper at `pages/blog/[slug].vue`
carried `lg:px-0 lg:pb-0`, zeroing both, while every neighbouring section on the
page sat at 60px. That was the visible symptom of a structural gap: there was no
shared gutter anywhere — no `theme.container`, nothing in `main.css`, no padding
on `layouts/default.vue` — so each section invented its own value. Fourteen
different desktop gutters were in play, plus a `px-2` carousel track, two
`px-0` rows, and a doubled ~96px gutter in `UgcGallery`.

- `assets/css/main.css` — new `@layer components` with **`.page-gutter`**
  (`px-5 lg:px-[60px]`, the Figma section gutter) and **`.section-y`**
  (`py-12 lg:py-[90px]`). Both are commented in place with the reasoning.
- Every full-width section across Home, About, Sustainability, Shop, Blog and
  the checkout/booking/order-confirmation stubs now uses them.
- **Large gutters that were really content measures became max-widths.** The
  article prose (`lg:px-[228px]`), `EditorialPair` (185px), `ValueProps` and the
  testimonial rail (77px), `ProductReviews` and shop recommendations (196px),
  `ExploreGrid` (200px) and `StatementSection` (258px) now carry the standard
  gutter plus `mx-auto max-w-[Npx]`, where N reproduces the Figma width at the
  1440px frame. They no longer over-stretch above 1440px either.
- `components/blog/RelatedPosts.vue` now owns its own section chrome (gutter,
  rhythm, and a **visible "More Stories" heading** matching "Shop Our Products"
  above it) instead of depending on a wrapper to supply padding; the wrapper in
  `pages/blog/[slug].vue` is gone.
- Deliberately left full-bleed: `SloganTicker`, the `FeatureSection` image half,
  and the wide `<img>` bands on the About page.
- Deliberately unchanged: the app chrome — see open decision #8 below.
- `npm run build` passes.

### 20 August 2026

#### Announcement-bar flag now reflects the visitor's country

The static US flag SVG in `components/layout/Header.vue` was a design export,
not a signal. It is now resolved per visitor, server-side, and deliberately
awkward to move with a VPN.

- `server/utils/geo.ts` — the resolver. Trust order: CDN geo header
  (`cf-ipcountry`, `x-vercel-ip-country`, …) → IP geolocation → browser
  timezone. The timezone only ever *corrects* the first two, never stands in
  for them.
- `server/utils/timezone-countries.ts` — 468-entry IANA zone → ISO country
  table, **generated from the system tzdb `zone.tab`**. Regenerate it when
  tzdb ships new zones; do not hand-edit.
- `server/api/geo.get.ts` — the one endpoint. Nothing in its request shape lets
  a caller name a country outright.
- `composables/useVisitorCountry.ts` — resolves during SSR (so the first paint
  is already right for most visitors), then re-asks on mount with the browser
  timezone attached.
- `utils/geo.ts` — shared types plus `flagUrl()` / `countryName()`.
- Flags come from the `flag-icons` package, served straight out of
  `node_modules` via `nitro.publicAssets` at `/flags/{cc}.svg`. Nothing is
  vendored into `public/`, and a visitor downloads exactly one 300-byte SVG.

**Why a VPN has trouble with it.** A commercial VPN rewrites the exit IP but
not the operating system clock. So when the IP sits on a hosting/VPN ASN (org
name matched against a keyword list) *and* its country disagrees with the
browser timezone, the timezone wins — that is the honest signal. Two further
locks: the browser's claimed IANA zone is cross-checked against its own
`getTimezoneOffset()`, so editing the zone string alone gets the hint
discarded; and the per-visitor cache cookie is HMAC-signed, since an unsigned
one would have been a free country override.

**What it does not stop**, and nobody should claim otherwise: a VPN user who
also changes their OS timezone, or a residential-proxy exit on an ASN that
reads as consumer broadband. Both come back as `confidence: 'low'` with
`vpnSuspected: true` on the API response, so anything built on top of this can
decide for itself how much to trust the answer.

**One deployment caveat.** The flag is now per-visitor content inside SSR'd
HTML. `/api/geo` sends `cache-control: private, no-store`, but if a CDN is ever
put in front of the storefront with full-page caching enabled, the first
visitor's flag would be served to everyone. Either vary the page cache on the
edge country header or render the flag client-only at that point.

Config is all optional — see the new geo block in `frontend/.env.example`.
`NUXT_GEO_SECRET` should be a stable random value in production; without it the
cookie signing key changes on every restart and every visitor is re-looked-up.


#### Sustainability page — new route `/sustainability`

Figma node `10:1163`.

- `pages/sustainability.vue` + `components/sustainability/` — `HeroSection`,
  `ArticleGrid`, `SloganTicker`, `ProgressGrid`, `SocialCta`.
- Extracted `components/blog/FeatureCard.vue` — the large editorial card is the
  same component in Figma as the article page's "More stories" card, so
  `RelatedPosts` and the Sustainability listing now share one implementation.
- `BrandButton` gained a `shape` prop (`block` | `soft`) for the design's
  soft-cornered mixed-case buttons, instead of a second button component.
- Three tokens added to `tailwind.config.ts`: `display-brand`,
  `display-heading`, `action`.
- **The slogan ticker is live text, not the exported bitmap.** Figma exports it
  as a 2654px image clipped at both edges — a marquee. As an image it could not
  scroll, could not be read aloud, and would crop unpredictably. It is now real
  text with a CSS marquee that respects `prefers-reduced-motion`.
- **Load More is functional**, paging six at a time. Until the CMS exists the
  fallback pool is the six designed stories plus existing news posts in the same
  programme categories, so the button has something to do.
- Five of the eight Figma exports were **already in the repo under different
  names** — matched by checksum, not filename. Only two new image files.
- **Bug fixed:** `pages/blog/[slug].vue` resolved fallback posts from
  `DESIGN_POSTS` + the related-posts trio, so three of the new Sustainability
  slugs would have 404'd from their own cards. It now resolves from
  `SUSTAINABILITY_POSTS`; `RELATED_POSTS` became dead and was removed.
- **Routing:** the header's "Sustainability" tab, the footer's "Environmental
  Initiatives", the home sustainability banner CTA and the "Cleaner Footwear"
  editorial card all pointed at `/about#sustainability` as a stand-in. They now
  point at the real page.

#### About page — `/about` rebuilt

Figma node `6:726`. Previously a bare CMS-body dump.

- `pages/about.vue` + `components/about/` — `SectionNav`, `HeroSection`,
  `StatementSection`, `FeatureSection`, `ExploreGrid`.
- `FeatureSection` is one reusable mirrored block covering all three story
  sections via `reverse` / `tinted` / `contain` / `height` props.
- The CMS hook is preserved: `GET /pages/about` still runs, and its `body`
  overrides the opening manifesto when the admin has written one.
- Sections carry `id="factories"` and `id="sustainability"`, which the footer
  and header already deep-link to.
- Four tokens added to `tailwind.config.ts`: `timberwolf`, `display-xl`,
  `display-statement`, `display-section`. Eight images committed to
  `public/design/`; two 8MB exports downscaled to under 1MB.
- `aboutSectionNav` added to `utils/navigation.ts` for the page's own tab row.
- **Bug fixed:** `Header.isActive()` stripped the hash before comparing, so
  `/about` and `/about#sustainability` both matched path `/about` and *both*
  tabs underlined. It now compares the anchor, gated behind a mounted flag —
  the hash never reaches the server, so an ungated check would cause a
  hydration mismatch.

#### Documentation

- This file added, and a "Team status log" section added to `CLAUDE.md` so it
  gets updated as part of each change rather than retroactively.

### 19 August 2026

#### Header search panel (01:06–01:08) — uncommitted

- `components/layout/SearchPanel.vue` — the search band under the nav rows
  (Figma `6:552`), with four "Popular Categories" tiles that resolve to
  filtered shop listings rather than bespoke landing pages.
- `pages/shop/index.vue` now honours a `?q=` term, matching against name,
  colour, product type and tags, and forwards it to the API.

#### News & Events (00:06–00:08) — uncommitted

- Listing (`pages/blog/index.vue`, `BlogCard`, `BlogList`) and article page
  (`pages/blog/[slug].vue`, `BlogPost`) built from Figma `10:906` / `10:1405`.
- `BlogShare.vue` — X / Facebook / LinkedIn share rail, resolving the canonical
  absolute URL via `useRequestURL` so it is correct under both SSR and client
  navigation.
- `utils/newsPosts.ts` holds the designed content. Only the "Tyred of Waste"
  article is drawn in full, so it is the only entry with body blocks; the
  others carry listing metadata and their detail pages say so rather than
  inventing an article.
- Article body styling is scoped CSS on the rich-text container, not utility
  classes, since the CMS will supply raw HTML.

#### Product detail + cart (00:00–00:02) — commits `24bd702`, `393413a`

- Product detail page: `ProductGallery`, `ProductPurchasePanel`,
  `ProductReviews`, `TransparentPricing`, `BenefitIcon`, `StarRating`.
- Slide-out cart: `CartDrawer`, `CartLineItem`, `CartRecommendations`, backed by
  an expanded `stores/cart.ts` and a `cart-hydrate` plugin.
- `utils/designCatalogue.ts` (515 lines) — the full designed product catalogue
  standing in for Feature 2.
- Cost-breakdown, gift, return and shipping icons added under
  `public/design/icons/`.
- `393413a` then re-centred the brand logo in the header.

### 18 August 2026

#### Shop listing, mega menu, brand assets (23:39) — commit `2752742`

- Shop listing (`pages/shop/index.vue`, 271 lines) with `ProductFilter`,
  `ProductCard`, `ProductGrid`.
- `MegaMenuPanel` + a heavily reworked `Header`; `utils/navigation.ts`
  established the nav model, including the `placeholder` flag convention.
- Brand assets (logo variants, favicons, `og-image`) added for both the
  storefront and admin apps; `nuxt.config.ts` head config for icons.
- `utils/catalog.ts`, `PriceDisplay` and `formatters` for GHS/USD display.

#### Base homepage (20:19) — commit `d27cccb`

- All eight home sections: `HeroSection`, `FeaturedCollection`,
  `SustainabilityBanner`, `NewsCarousel`, `TestimonialCarousel`,
  `EditorialPair`, `UgcGallery`, `ValueProps`.
- `Header` and `Footer` filled out; `BrandButton`, `CarouselArrow`,
  `CarouselDots`, `NewsletterForm`.
- `useScrollRail` composable for the carousels.
- `tailwind.config.ts` seeded with the Figma design tokens — the colour,
  type-scale and naming conventions everything since has followed.

> **Two commit subjects are offset from their contents.** `2752742` ("added
> single product page") actually delivered the *shop listing*, filters and mega
> menu; `24bd702` ("added product listing, single product and side cart views")
> delivered the *product detail page* and cart. Go by the file list, not the
> subject line, when reading `git log`.

> **Uncommitted work.** Everything from 19 Aug 00:06 onward — News & Events, the
> search panel, About, Sustainability — is still in the working tree. Commit it
> before branching, or the "last commit" reference above will mislead you.

### Before this window

`6409e46` (15 July) — initial scaffold: storefront, admin dashboard and Laravel
API, per the folder structure in `README.md`.

## What is left to do

### Admin audit (31 Oct): what's left

1. **Click every new control in a browser** against a running API. The admin
   builds and the API changes are tested, but the screens haven't been clicked
   through. The refund in particular wants one real Paystack test refund.
2. **Audit log retention** (open decision 28 asked about it): rows are kept
   indefinitely. Say if they should be pruned after some period.
3. **Storefront:** a post's `meta_description` now reaches it, but
   `pages/blog/[slug].vue` still describes a post by its subtitle (the
   excerpt). Use `meta_description` first if the client wants the two to
   differ.
4. Not built, by choice: product **Import** and **Duplicate**.
5. **Paid events: a cancellation and refund rule** for the client to set (how late someone can cancel and get money back). Until then staff refund case by case from the booking's side view. Nothing in `GOLD_COAST_TOKOTA.md` covers it, so none was invented.


### WhatsApp (phases 0–4 built 19 Oct)

1. **The client's Meta setup** (decision 49): a verified Meta Business and a
   Meta app, the official number confirmed (§12) and connected with
   coexistence, the five templates approved, and a per-message budget. Then
   set the six `WHATSAPP_*` variables and the webhook (`docs/deploy/contabo.md`).
2. **Run the rehearsal in `docs/deploy/whatsapp-rehearsal.md`.** Round A on
   Meta's test number, round B on a spare Business-app SIM (the only way to
   confirm the coexistence payloads). Turn on `WHATSAPP_LOG_PAYLOADS` locally
   while doing it.
3. **Click through the inbox in a browser** against a running API. Every
   call the screens make passed a scripted walkthrough on 22 Oct, but the
   screens themselves still need a person: `/inbox`, the context panel, the
   order builder and the two new tabs. Local data from that walkthrough (Ama
   and Kofi) is there to click through.
4. **Paystack link lifetime.** Open (don't pay) the resent test link from the
   22 Oct entries after 11:00 UTC on 23 Oct. If they've died inside the 24-hour hold,
   consider Paystack's Payment Requests API inside `PaystackService`.
4b. **Production migrations.** Confirm the five 19 Oct migrations ran on
   Neon (`migrate:status` on the box).
5. **Not built, by decision:** AI-drafted replies, and product slots in quick
   replies (see the phase 4 entry).

### Backend — the critical path

This section used to open "Almost nothing exists yet." That has not been true
for a while. Feature 2 is done and its contract is closed (27 Aug); Feature 3's
hard part — reservations with row-level locking — is written and tested; the
scheduler runs `RefreshFxRate` hourly and `ReleaseExpiredReservations` every
five minutes. What is missing is the transactional half.

**Every third-party credential in `backend/.env` is empty** (13 of 15 values).
Paystack and Stripe test keys are self-serve; Fish Africa, Yango, DHL and
exchangerate.host need a human to request business access. Those requests have
lead times measured in days, and they gate items 3–6 below — start them now,
not when you reach the stage that needs them.

**Hosting move (10 Oct).** Neon is done. Set up the Contabo
server (`docs/deploy/contabo.md`; shared with IRIS, see 15 Oct) and the two R2 buckets, then point the
Vercel apps' `NUXT_PUBLIC_API_BASE` and Paystack's webhook at
`api.goldcoasttokota.store`. Uploads (D3) are durable once R2 is configured.
The admin product editor can now gain a photo upload control.

In dependency order:

1. ~~**Feature 2 — Catalogue & pricing.**~~ — **closed 27 Aug.** Tables,
   `ProductController`, `FxRateService` and the full storefront contract all
   exist; see `docs/api-contract.md`. The FX provider is chosen
   (exchangerate.host) and `RefreshFxRate` is scheduled — only the access key
   is missing. ~~*What is left: server-side listing filters.*~~ — **filters,
   search and sorting closed 8 Sep**; `sort=top-rated` is the one part that
   cannot be built, because it needs the reviews model open decision 24 is
   waiting on.
2. ~~**Feature 3 — Inventory.**~~ — **closed 27 Aug.** Reservations with
   row-level locking, the scheduled release job, `GET /products/{slug}/stock`
   and `GET /admin/inventory` with the low-stock filter all exist and are
   tested. ~~*What is left is on the storefront:* `[slug].vue` doesn't pass
   `liveStock` to `ProductPurchasePanel`.~~ Wired 22 Oct.
3. **Feature 4 — Checkout & payments.** *Code-complete, waiting on one key.*
   `POST /checkout/session`, `GET /orders/{reference}`, `PaystackService`,
   `POST /webhooks/paystack` with `processed_webhook_events` idempotency, and
   the `OrderPaid` event that finalises inventory all exist and are tested
   (28 Aug). §13 settled the gateway question — Paystack for both currencies,
   no Stripe. *What is left is `PAYSTACK_SECRET_KEY`*, which is self-serve and
   an hour of somebody's time. The notification listener landed on `OrderPaid`
   on 8 Sep, so a paid order now emails the customer.
4. **Feature 5 — Delivery.** **Phases 1–3 of 4 landed 11 Oct** (see Recent changes): zones,
   regional rates, quote-before-pay, shipments, manual dispatch, Yango for
   Accra, and DHL Express abroad (rates, customs data, labels, pickup,
   tracking). *What is left:* checking the DHL payloads against DHL's test API,
   which no credentials exist for yet; and phase 4, Swoove as the Accra
   fallback. **Needed from a human before each one:**
   - Regional rates for the 16 regions, and the Accra polygon (Yango can
     supply its own service area).
   - The pickup address, coordinates and contact.
   - Yango API token.
   - DHL account number, API credentials, billing currency, and confirmation
     that DAP is allowed.
   - Swoove API reference and test key (developer@swoove.delivery).
   - Google Maps key.
   - `OPS_ALERT_EMAIL` and `OPS_ALERT_PHONE`.
5. **Feature 7 — Bookings.** Workshop sessions with capacity + waitlist and the
   unlimited DIY queue exist; the programme behind them landed 28 Aug (§15's six
   experiences, `GET /workshop-types` public and admin). ~~*What is left:* an
   upload endpoint for DIY reference images.~~ — **the upload endpoint landed
   8 Sep** (`POST /booking-uploads`, with a daily prune of abandoned files);
   the storefront form uses it since 22 Oct. *What is left is the
   by-appointment enquiry path*, since three of the six experiences have no
   bookable date to attach a booking to — open decision 35, a business
   question.
6. ~~**Feature 8 — Notifications.**~~ — **closed 8 Sep.** All five triggers
   dispatch behind a swappable `NotificationChannel`; email needs no
   credential (`MAIL_MAILER=log`), and SMS falls back to `LogSmsChannel`
   until Fish Africa keys exist. *What is left is the credential and a
   sandbox test — Ghana network delivery rates unverified (README
   "Clarifications Needed" #3) — plus correcting `FishAfricaSmsService`'s
   request shape against the live API, which has never been run.*
7. ~~**Feature 9 — CMS + admin API.**~~ — **the specified half closed 27 Aug, and role enforcement 28 Aug.**
   Products, inventory, feedback, orders, bookings, workshop sessions,
   dashboard metrics, blog, pages, site settings, newsletter and taxonomy all
   exist, and `PageEditor` submissions are sanitised server-side. Returns and the workshop programme
   followed on 28 Aug once the brand document supplied their rules, and the
   four role tiers are enforced server-side for the first time. *What is left is
   the 5 admin paths that are in neither document and have no model* — see open
   decision 28. That is a scope conversation, not a task.

8. **Customer accounts.** ~~Register/login/logout/me, order history.~~ —
   **closed 27 Aug.**

### Storefront

- ~~**Booking page** (`/booking`) — the four components are stubs.~~ — **closed
  27 Aug.** Sessions are fetched, capacity and waitlist render, and both forms
  now send the payload `StoreBookingRequest` actually validates. What is left is
  backend: an upload endpoint for DIY reference images (the form records the
  file *name* and asks the customer to send the photo over WhatsApp, because
  `details.reference_image` is typed as a string and nothing accepts a binary).
- ~~**Drop the USD branch at the payment step.**~~ — **closed 1 Oct** with the
  checkout wiring. `PaymentStep` redirects to `authorization_url` for both
  currencies and no longer mentions Stripe.
- ~~**Name the workshop on the booking page.**~~ **Closed 22 Oct** (see that entry). Original note: Sessions now carry
  `workshop_type` (`GET /workshop-sessions`), and `GET /workshop-types` lists
  all six experiences including the three that run by appointment and never
  appear in the session list.
- ~~**Wire `useInventoryPolling`**~~ **Closed 22 Oct** (see that entry). Original note: into `ProductPurchasePanel`'s `liveStock` prop
  once `GET /products/{id}/stock` exists. Per-size stock is real in the product
  payload as of 27 Aug, so the panel is correct without polling — it just will
  not update while someone is looking at the page.
- **Checkout + order confirmation** — both built out (26 Aug), but inert at the
  payment boundary until `POST /checkout/session` and `GET /orders/{id}` exist.
- **Wire the pages to real endpoints** as each API lands, and delete the
  corresponding design fallback.
- ~~**Routes referenced by the footer/nav that do not exist yet**~~ — **closed
  26 Aug.** All 22 are built. A router warning in dev is now a regression, not
  something to expect; that is the fastest check that a nav change is sound.
- ~~**Customer auth is inert.**~~ **Closed 22 Oct**: live on the storefront,
  including password reset (see that entry); profile editing still needs
  `PATCH /me` on the API. Original note: The pages are complete and validate, but nothing
  authenticates until the storefront is wired up. The backend side is now done
  except profile editing: register / login / logout / me landed 27 Aug and
  **password reset on 8 Sep** — though the storefront has no
  `account/reset-password` page for the emailed link to land on yet. The model side is
  already done: `Customer` is an `Authenticatable` with `HasApiTokens` and hashed
  passwords, the `web` guard is configured, `passwords.customers` is wired, and
  Sanctum's `guard` array lists `web`. Grep `AUTH_ENABLED` for the frontend side.
- ~~**`stores/auth.ts` types `user.id` as `string`**~~ **Closed 22 Oct**:
  the API sends it as a string (`CustomerResource`), so the type is right.
- **The legal and help pages are unreviewed placeholder copy.** See the open
  decisions table — this is the highest-risk item on this list before launch.
- **The announcement bar needs an admin editor.** `SiteSetting.announcements`
  is a JSON array on the API and the storefront renders it, but the admin app
  has no field for it, so today it can only be changed by re-seeding. It is the
  place the brand's delivery and payment claims live — see the open decision
  about the mockup's copy.
- ~~**Sitemap misses blog posts and products**~~ **Closed 22 Oct** (see that entry). Original note: `@nuxtjs/sitemap` can't enumerate
  `[slug]` params. `server/api/__sitemap__/urls.ts` does this for legal and help;
  extend it.
- **Currency toggle does not follow the flag.** The header knows the visitor's
  country but `stores/currency.ts` still defaults everyone to GHS. The cookie
  half of this is done (27 Aug — `gct_currency`, and an explicit choice already
  wins), but the *geo default* is deliberately still not wired: deciding
  GH → GHS / everyone else → USD is a commercial decision, not a technical one.
- **`public/design/flag.svg`** is now unused; kept only as the original Figma
  export. Delete it once nobody wants the reference.
- ~~**Placeholder nav targets** are flagged `placeholder: true`~~ — **closed
  27 Aug.** Nothing in `utils/navigation.ts` carries the flag any more: the
  seven mega-menu categories went with the Template B nav, the menus now link
  only to filters `/shop` implements, and the Annual Impact Report tab was
  removed with the About section-nav trim. The flag is gone from the types too,
  so re-add it deliberately if a stand-in destination ever comes back.

### Admin dashboard

The frontend is built. What it needs from the backend, in the order the screens
will light up:

1. **The `/api/v1/admin/*` surface** — ~21 paths. The exact list is the routing
   table in `admin/fixtures/index.ts`; each key there is an endpoint the UI
   already calls, and the fixture next to it is the response shape it expects.
   **27 of 30 now exist** — the product reads closed on 8 Sep; what is left is
   the inbox (×3), activity and audit, which is open decision 28, not a task.
2. ~~**Admin login**~~ — **closed 1 Oct.** `pages/login.vue` signs in through
   `GET /sanctum/csrf-cookie` → `POST /admin/login`, `plugins/session.client.ts`
   restores the session from `GET /admin/me`, and `middleware/auth.global.ts`
   gates every page.
3. **Widen `admin_users.role`** from `enum('admin','staff')` to four values
   (`super_admin`, `admin`, `staff`, `intern`) and add a nullable
   `access_expires_at` timestamp plus an extensions audit trail. The middleware
   aliases need a matching third/fourth tier.
4. **Extra `Page` slugs** — `shipping-and-delivery`, `returns-and-exchanges`,
   `privacy-policy`, `terms-of-service` alongside `about`.
5. **A `diy_turnaround_tiers` structure**, replacing `SiteSetting`'s single
   `diy_turnaround_estimate` string.
6. **Server-side HTML sanitisation** on every CMS save. The editor emits HTML;
   README Feature 9 names stored XSS explicitly and no client-side escaping
   substitutes for it.
7. **WhatsApp Cloud API + a webhook receiver**, *if* the inbox is to go live —
   see the scope note in the 21 Aug entry. This is new scope, not configuration.

### Cross-cutting

- **Feature 10 — SEO.** `@nuxtjs/sitemap` is installed and `useSeoMeta` is on
  every built page; structured data and social cards still to do.
- **Feature 11 — Analytics.** Page views by Vercel Web Analytics since 28 Oct
  (turn it on in the Vercel project). The GA4-shaped events in `useAnalytics`
  go nowhere until a tag is chosen; purchases are mirrored server-side.
- **Feature 14 — Testing.** No test infrastructure on either side yet.
- **GSAP motion.** Only `GsapHeroIntro` and `GsapScrollReveal` exist. Phase 3d
  calls for a fuller motion pass on Home/About.

---

## Known issues and open decisions

| # | Issue | Notes |
|---|---|---|
| 49 | **WhatsApp Cloud API: the client has to arrange Meta access before phase 1 can go live** | The live inbox, Order on WhatsApp and the status templates (19 Oct entry) need things only the business can provide: (1) a **verified Meta Business** account and a Meta app; (2) **coexistence onboarding** of the brand number through Embedded Signup. §12 says the number on file (+233 257 534 297) is *not* confirmed as the official one, so confirm it first: onboarding the wrong number moves the wrong chats; (3) **approval of the utility templates**, with copy the client signs off, each with its body values in order: `payment_link` (first name, order number, total, link), `order_confirmed` (first name, order number, total), `order_dispatched` (first name, order number), `booking_confirmed` (first name), `waitlist_place_open` (first name). Names are overridable with `WHATSAPP_TEMPLATE_*`; see `config/whatsapp.php`; (3b) **turning off the phone app's own greeting and away messages** before the inbox's automatic replies are switched on; (4) a budget for **Meta's per-message charges** on business-initiated templates in Ghana (replies inside the 24-hour customer window are free). Check current rates before quoting a figure. Meta's current coexistence requirements (app version, how long the number must have been active, unsupported features) are to be checked at the start of phase 1, not assumed. Phases 0 and 2, and most of 1, 3 and 4, can be built and tested against a logging client without any of this. **Waiting on the client.** |
| 37 | ~~**Seeded stock is a placeholder, not a count**~~ | **Closed 30 Sep.** The brand will enter counts from the admin inventory screen. Production seeds 0 per size; only local/test databases get the nominal 5. **Until counts are entered, every product in production reads OUT OF STOCK.** |
| 46 | **Shipping updates go by email and SMS, not WhatsApp** | **Update 19 Oct, phase 4 built:** order, dispatch and booking updates now also go on WhatsApp, but only to customers who have written to the brand there (WhatsApp's opt-in rule), and outside the 24-hour window only through approved templates (row 49). Live once the number is connected. §8 and §22.17 promise shipping updates "via Email, WhatsApp". There is no WhatsApp channel (only wa.me links), so the dispatch message goes by email and Fish Africa SMS. **Decide** whether to add a WhatsApp Business API provider. |
| 47 | **Couriers are booked on "Mark as packed", not on payment** | README Feature 5 says the webhook books the courier. The shipping plan books it when staff mark the parcel packed (phase 2), because a Yango courier arrives within minutes and orders take up to 48 hours to process. Payment only opens a pending shipment. |
| 48 | **Unpriced Ghana regions get ₵25 (`SHIPPING_UNPRICED_REGIONS=fallback`)** | Chosen so deploying regional rates changed no price on day one. Once the 16 rates are entered, consider `refuse`, which sends unpriced regions to WhatsApp instead of charging a guess. |
| 44 | **The product page promised shipping and return terms GOLD_COAST_TOKOTA.md doesn't state** | **Partly settled 11 Oct:** free shipping is now an admin setting, *off* by default, so checkout no longer gives ₵0 above ₵1,500, and `/help/shipping` now says only what §8 says (1–2 business days in Ghana, no free-shipping line). *Still to decide:* whether free shipping is real policy. If it is, add it to the brand document and switch the threshold on in Settings → Delivery. Removed 9 Oct with the accordion. **"Extended returns through January 31"** contradicted §9/§21's 7-day window, which was wrong and has gone. **"Free shipping on all Ghana orders over ₵1,500"** is not in the doc either (it says shipping is "calculated at checkout based on destination, package weight and courier rates"), **but checkout really does it**: `YangoService::FREE_SHIPPING_THRESHOLD` charges ₵0 above ₵1,500, set to match this page's Figma copy. `utils/policyContent.ts` (`/help/shipping`) states it too, and gives Ghana delivery as "1–2 days in Accra, 2–4 elsewhere" where §8 says 1–2 business days. **"Free personalized note or marking during checkout"** has no source and no checkout field. **Decide:** is free shipping over ₵1,500 real policy? If yes, add it to the doc and put it back on the product page. If no, remove it from `YangoService` and `/help/shipping`. Either way, reconcile `/help/shipping` with §8. |
| 45 | **No care instructions for the sandals** | The new Materials & Care section lists materials and the handmade-variation note, then points to WhatsApp, because GOLD_COAST_TOKOTA.md has no care guidance (cleaning, water, storage, leather vs. recycled uppers). **The brand should supply it**, ideally per material, so it can become a field or a shared block. |
| 43 | ~~**The admin "Adjust" stock button does nothing**~~ | **Closed 1 Oct.** Opens `InventoryAdjustModal`, which PATCHes an absolute count and threshold and shows the API's refusal verbatim when checkouts hold more than the new count. **Stock still has to actually be entered in production** — every size there is 0 until somebody does. |
| 38 | **The real products have no copy** | No descriptions, no was-prices, no cost breakdown were supplied, and none were invented. The "Transparent Pricing" panel and description block are hidden for every product until the brand writes them. |
| 39 | ~~**Colourways are photos without variants**~~ | **Closed 2 Oct** — stock rows are colour × size; see the 2 Oct entry. Original note: | Each of the 63 photos is a different colour of a style, but `colors` is a swatch list with no link to an image or to stock, and sizes are the only inventory axis. A customer cannot currently say *which colour* they are buying. This is the "colour has become a variant" moment the 27 Aug migration comment anticipated — needs a `colour` on `variant_attributes` and per-colour images. **Build before launch.** |
| 40 | **Domfo's women's price cannot be represented** | Sheet: unisex, 500 male / 300 female, sizes 40–45. Seeded as men's at 500. Needs the women's size range from the client, then either a second product or per-variant pricing. |
| 41 | **Two things on the sheets still need the client to confirm** | (a) "Krakye" (folder) vs "Kyrakye" (sheet). (b) Whether the 28 styles should be grouped into merchandising collections — `FeaturedCollection.vue`'s fallback tiles still name Sikapa, Obrempong, Kentehene and others that do not exist in the data. *Settled 30 Sep: prices are cedis; the materials lists are stored verbatim.* |
| 42 | **One Opanyin photo is held back** | `IMG_4416` (beige woven upper) has a clasp resembling another brand's logo. Not published until the client confirms it is theirs to use. |
| 33 | **The brand document and the README disagree about Stripe** | README Feature 4 pairs Stripe with USD; `GOLD_COAST_TOKOTA.md` §13 names Paystack alone as the payment gateway, settles in GHS, and lists Visa/Mastercard/Verve under it. §22 says the document is the source of truth and not to change what it states, so **both currencies now route to Paystack** and `client_secret` is always null. The Stripe config binding is retained but unrouted, so restoring it is a factory change. **Needs a sentence from the business owner**: is dollar settlement through Stripe actually wanted, or was the README's split an assumption? |
| 34 | **Nobody has supplied email addresses for the five people §17 names** | The document gives Samuel Kumi-Gyau, Mary Seade, Isaac, Isaaka and Peter with their roles, job titles and tiers — everything a seeder needs except the one field an account is keyed on. Inventing addresses for real colleagues is not something a seeder should do, so the roster is unseeded and the only account on a fresh database is the test super admin. **Five email addresses closes it.** |
| 35 | **Three of the six workshop experiences cannot actually be booked** | §15 runs Corporate Team Building, Cultural Craft and International Visitor "By Appointment" — no standing schedule, so no `workshop_session` for a booking to attach to. `GET /workshop-types` advertises them and `requires_appointment` flags them, but a customer who picks one has nowhere to go except the WhatsApp link. An enquiry path (a booking with no session, or a routed form) is the fix; **whether it is a booking or an enquiry is a business question**, so it is not guessed. |
| 36 | ~~**Two tests fail on Postgres but pass on SQLite — neither is a production bug**~~ | **Closed 10 Oct 2026.** (b) and the seeder test were fixed as test bugs, and CI now runs the suite on Postgres 18. **(a) closed 10 Oct:** the webhook's marker and order update are one transaction now, with the duplicate caught outside it, and the replay test passes on Postgres. **Still open on Postgres:** (b) below, and `ProductSeederTest > each colourway has its own photographs`, which compares `colour_images` key order. `jsonb` does not keep key order, so this is a test bug too. Original note: Found by running the whole suite against a scratch Postgres database on 8 Sep, which is what issue 29 recommends. (a) `PaystackPaymentTest > a replayed webhook…` fails with `SQLSTATE[25P02] current transaction is aborted`. The webhook's idempotency catches a unique-constraint violation from `ProcessedWebhookEvent::create()`; on Postgres a failed statement poisons the surrounding transaction, and under `RefreshDatabase` **the test itself is that transaction**. In production there is no wrapping transaction, so the catch works and the endpoint is correct. It is still worth hardening — if anyone ever wraps that handler in a transaction, idempotency breaks on Postgres and only on Postgres; `insertOrIgnore` or a savepoint would remove the trap. (b) `FeedbackTest > feedback is listed newest first` passes `created_at` to `Feedback::create()`, but `created_at` is not in the model's `$fillable`, so it is silently dropped and both rows get the same timestamp — the ordering is then a coin flip that SQLite happens to win. A test bug, not an API bug. **Neither was touched on 8 Sep**: both are outside the catalogue-filter change, and quietly editing the payment path while doing something else is how a money bug gets in. |
| 30 | **Production serves the API with `php artisan serve`** | The Dockerfile's CMD is Laravel's built-in dev server: single-threaded, explicitly not for production in Laravel's own docs. It will work for a demo and fall over under real traffic. The fix is a proper process manager — FrankenPHP is the smallest change (one base-image swap plus a Caddyfile), php-fpm + nginx the conventional one. **Not done in the hardening pass deliberately:** it is a container change that cannot be verified without an actual deploy, and shipping an unverified web server swap is worse than a documented known issue. Needs one deploy to test. |
| 28 | **Five admin endpoints have a data model nobody can guess** | The admin app calls 30 paths; **27 now exist** (the two product reads landed 8 Sep). What is left is inbox (×3), activity and audit. **Returns and workshop-types came off this list on 28 Aug**: they were unguessable only because the README covers neither, and §9/§21 and §15 of the brand document write both out in full — which made them transcription rather than invention. The rest of the previously-listed set was built on 27 Aug once it was clear their shape was obvious. What is left — a 3-endpoint inbox, an activity feed and an audit log — **is in neither the README nor the brand document, and has no model.** Same pattern as the reviews UI: the inbox could be WhatsApp thread history, a ticketing system or email, and each produces a different schema; the audit log's retention and scope are policy questions with compliance weight. They fall back to fixtures with the demo-data chip, so nothing is broken; but this is unbudgeted scope and should be a decision, not a launch-checklist surprise. **Awaiting a decision on launch scope.** **Update 19 Oct:** the inbox part is decided: it is a live WhatsApp inbox on the Cloud API (see the 19 Oct entry), being built in phases 1–4. The activity feed and audit log are still open. |
| 29 | ~~**The test suite runs on SQLite; production is Postgres**~~ | **Closed 10 Oct 2026:** `.github/workflows/backend-tests.yml` runs the suite on both Postgres 18 and SQLite for every PR into `dev` or `main`. Original note: `phpunit.xml` sets `DB_CONNECTION=sqlite`. Every `jsonb` column is plain JSON under test, and Postgres-only SQL (`ILIKE`, JSON operators) passes or fails differently in the two. Already bit once — see the 27 Aug admin-operations entry. Nothing is wrong today; the fix is either running tests against Postgres in CI or keeping queries strictly portable. |
| 24 | **Product reviews are unplanned scope, and fully built** | `ProductReviews.vue` renders sort, a star filter, a rating distribution and a fit meter — and **no README feature covers reviews at all**. `rating` and `reviews` are the only two `ApiProduct` fields the API does not send; the section hides itself via `v-if` until it does. Before a `product_reviews` table gets built someone needs to decide **who writes reviews, whether they are moderated, and whether launch ships seeded ones**. Cheapest honest option if it is deferred: drop the section rather than leave it fixture-fed. **Awaiting a decision.** |
| 25 | ~~**Seeded collection assignments are a guess**~~ | **Closed 30 Sep.** The six demo products and their guessed collections are gone; the real catalogue is seeded with no collection at all. Whether the brand wants merchandising groupings above its 28 styles is issue 41. |
| 26 | **Listing filters only ever see the first page** | The shop page sends `type`, `color`, `size`, `width`, `category`, `q`, `sale` and `sort` as query params, `ProductController::index` ignores every one of them, and `matchesFilters()` filters client-side over a 12-per-page response. Invisible at six products; wrong at sixty. Server-side filtering is the fix — see `docs/api-contract.md`, "Known gaps". |
| 27 | **The third-party credentials are still empty** | Everything in `backend/.env` for Paystack, Yango, DHL, Fish Africa and exchangerate.host. **Paystack is now the whole of the payments story** (§13) and its test key is self-serve — an hour of somebody's time, and the only thing between `PaystackService` and a working checkout. The rest need business accounts requested by a human, with real lead times — **they gate Features 4, 5 and 8, so request them now**, not on arrival at the stage. Stripe's keys are no longer needed unless the business overrules §13. |
| 1 | ~~**Site-wide horizontal overflow below ~500px**~~ | **Closed 21 Aug 2026.** Measured rather than estimated: the document never actually scrolled sideways, but the sign-up link did overlap the currency cluster by 41px at 320px and 375px. The cluster is a normal flex child now, and the message runs through a marquee below `sm` — the treatment Kirk chose. |
| 14 | ~~**Every legal and help page is unreviewed placeholder copy**~~ | **Mostly closed 28 Oct.** Shipping, Returns, Privacy and Terms are now GOLD_COAST_TOKOTA.md §8 to §11, the client's own text, shown without the draft banner. Do Not Sell, Supply Chain and Vendor Code were removed. **Still open:** `/help/bulk-orders` and `/accessibility` are placeholder with the banner, until the client sends wording or publishes it in Content › Pages. |
| 15 | ~~**DEI has no link anywhere**~~ | **Closed 28 Oct:** the placeholder DEI section is removed from `/careers`. It comes back if the client supplies wording. |
| 16 | **The testimonial names a product that doesn't exist** | *(9 Oct: the testimonial block was removed from the home page, so this no longer shows anywhere. Still needed if the review comes back.)* Aseye Bakah's review credits "The Original Ahenema"; that slug is in no fallback set and no fixture. The link renders as plain text until it resolves. Confirm the real SKU with the brand. |
| 17 | ~~**"Sign Up For Texts" links to an email form**~~ | **Closed 27 Aug 2026.** The announcement bar was rebuilt as the approved mockup's rotating strip and that copy no longer exists. |
| 21 | **The approved mockup asserts two things the project cannot back up** | Template B's announcement bar reads "Free delivery in Accra" and "Order online, pick up in Osu". Checkout charges GH₵25 for Accra delivery, and the address on file in the brand PDF is Haatso, not Osu. Neither line shipped. The bar renders "Handcrafted in Ghana / Pay with MoMo or card / We ship worldwide" instead, and `SiteSetting.announcements` makes the real copy a settings change rather than a deploy. **Confirm both claims with the brand**, then set them. |
| 22 | **DIY reference images are not uploaded** | The booking form has the mockup's dropzone, but `StoreBookingRequest` types `details.reference_image` as a string and no endpoint accepts a binary. The form records the file *name* and tells the customer, in place, to send the photo over WhatsApp with a prefilled link. Honest, but it is a stopgap — an upload endpoint (and storage) is the real fix. |
| 18 | ~~**The footer lists two identical sitemap links**~~ | **Closed 27 Aug 2026.** Both went when the footer was cut back to the approved mockup's link set. A product sitemap is still worth emitting — see the sitemap item under *What is left to do*. |
| 23 | **Seven routes now have no inbound link** | Cutting the footer back to the mockup orphaned `/gift-cards`, `/international`, `/accessibility`, `/affiliates` and three `/legal/**` drafts. They resolve and stay in the sitemap. Four are placeholder-by-design, but **`/accessibility` and `/international` are real content** — decide whether they earn a link somewhere (a slim utility row in the bottom bar would hold both) or stay unadvertised until launch. |
| 19 | ~~**Gift cards are announced but don't exist**~~ | **Built 28 Oct, off until switched on.** API and admin on `feat/backend`, storefront on `feat/storefront-pages`; see that day's entries. *For the client:* the amounts, any expiry and the terms, set in Settings › Gift cards, then switch it on. |
| 20 | **`/size-guide` conversions are the standard ladder, not measured lasts** | The EU/UK/US table is the generic conversion, not Gold Coast Tokota's own lasts. It now appears in two places, `/size-guide` and the product page's size guide modal, both from `utils/sizeGuide.ts`. A chart wrong by half a size causes returns — confirm against production lasts before launch. |
| 2 | **About price-breakdown artwork is Everlane's** | The Figma export (`about-price-breakdown.png`) has "Everlane T-shirt vs Traditional Retail" and USD figures baked into the bitmap. Needs real Gold Coast Tokota cost data. Cannot be fixed in code. |
| 3 | **About "Designed to last" copy was rewritten** | Figma's text names Everlane, cashmere sweaters and Peruvian Pima tees. Adapted to the brand. All other copy is verbatim from the design. |
| 4 | **"Our Carbon Commitment" is tagged `Style`** | Straight from Figma `10:958`; looks like a design slip. Transcribed faithfully — flag if it should read Sustainability. |
| 5 | **FX provider chosen, key missing** | No longer blocks Feature 2 — that shipped 27 Aug. README "Clarifications Needed" #2. The *frontend* half is no longer blocked as of 27 Aug — `plugins/fx-rate.ts` consumes `GET /fx-rate`, and prices fall back to cedis when no rate is available rather than rendering `$0`. What is still missing is a real provider behind `FxRateService`; it currently serves a `seed-placeholder` rate. |
| 6 | **Fish Africa coverage unverified** | Blocks confidence in Feature 8. README "Clarifications Needed" #3. |
| 7 | **Engagement end date unconfirmed** | README "Clarifications Needed" #1. |
| 8 | **App chrome is 8–12px out of alignment with page content** | Content now sits at a 60px desktop gutter everywhere (`.page-gutter`). `Header.vue` is still at 68px, `Footer.vue` at 72px, `MegaMenuPanel.vue` at 140px and `SearchPanel.vue` at 156/326px — all Figma-exact. Moving them to 60px would line the nav and footer edges up with the content below, but it visibly changes brand chrome. **Awaiting a decision.** |
| 9 | ~~**Marquee line-height on the Sustainability masthead**~~ | **Closed 27 Aug 2026.** The masthead was the only user of `display-brand`, whose 176/96 Figma leading measured 66px at the 36px mobile floor. It went with the About/Sustainability merge — About already had a hero, and a second brand-sized wordmark mid-page read as a different page starting. The token is still defined and now unused; delete it if nothing claims it. |
| 11 | **The WhatsApp inbox implies scope README does not cover** | README Feature 6 specifies a `wa.me` deep link and states "no API integration required". `/inbox` needs the Business Cloud API, a verified WABA, approved templates and a webhook receiver. It ships as a clearly-labelled simulation; **whether to fund the real integration is awaiting a decision.** |
| 12 | ~~**Role model disagrees across sources**~~ | **Closed 28 Aug 2026.** `GOLD_COAST_TOKOTA.md` §17/§18/§22.14 settled it. The enum is a string, `super_admin` exists, and the two role middlewares were replaced by one capability check mirroring `admin/utils/permissions.ts` — because §18's line about Admins not touching system settings or payment credentials cannot be expressed as "admin or not". `intern` was kept: not in the document, but not contradicted by it, and already shipped. **Still open, and small: nobody has supplied email addresses for the five people §17 names**, so the roster cannot be seeded. |
| 13 | **WhatsApp number is provisional** | §12 gives `+233 25 753 4297` annotated "(update with official number)". Seeded into site settings and surfaced with a warning on `/settings/whatsapp`. As of 28 Aug the address, trading hours, greeting and tagline sit beside it as editable columns, so correcting the number is a settings change rather than a deploy. **Still needs confirming before launch.** |
| 10 | **`Toast.vue` has no placement, and no consumer** | It renders in normal flow with no shared region in `layouts/default.vue`, so every caller would invent its own positioning. Nothing mounts it yet, so where toasts appear, how they stack, and whether they clear the fixed WhatsApp button is undecided. Width is bounded; placement is **awaiting a decision** when something first needs it. |

---

## Conventions worth knowing before you edit

- **Design fallback pattern.** Every page fetches its API endpoint, catches the
  failure, and falls back to hardcoded content transcribed from Figma
  (`utils/designCatalogue.ts`, `utils/newsPosts.ts`). This is deliberate: the
  pages render their designed state before the backend exists. When an endpoint
  lands, wire it up *and remove the fallback*.
- **Design tokens live in `frontend/tailwind.config.ts`**, each annotated with
  its Figma style name. Add tokens there rather than using arbitrary values, so
  design and code stay reconcilable. The gold/chrome block at the bottom of the
  colour list is annotated separately on purpose — it comes from the approved
  Template B mockup and the brand PDF, not from the Figma file, and trying to
  reconcile it against a Figma style name will waste your afternoon.
- **Dark chrome needs `.chrome-dark`, and light panels inside it need
  `.on-light`.** The base `:focus-visible` ring is graphite and vanishes on the
  header and footer ground; a white one vanishes on the mega menu. Both classes
  are in `main.css`. If you add a light panel inside the header, mark it.
- **One size picker: `components/shop/SizeSelector.vue`.** The card and the
  detail panel both use it, at `sm` and `lg`. Do not write a third — the
  three-state treatment (and especially the struck-through unavailable state) is
  the part customers read, and two versions of it drift.
- **Adding to the cart goes through `useAddToCart()`.** The synthetic
  `inventoryItemId` has to match everywhere or the same pair added from two
  places becomes two cart lines.
- **Breakpoints are a ladder, not a switch.** base = phone · `sm` (640) large
  phone, 2-up grids · `md` (768) tablet, side-by-side splits begin · `lg` (1024)
  full desktop structure · `xl`/`2xl` reclaim width. **Never jump base → `lg`** —
  that is the bug this codebase started with, and it puts a phone layout on every
  tablet. Tailwind defaults; no `screens` override.
- **Display type is fluid, not stepped.** The display tokens in
  `tailwind.config.ts` are `clamp()` values that hit their exact Figma pixel size
  at 1440px. Name one token; do not write `text-a lg:text-b`.
- **Images get `aspect-[w/h]`, not a pixel height.** A fixed height on a fluid
  width re-crops the photo at every viewport.
- **44px minimum tap target.** Grow the *button*, keep the drawn dot or swatch at
  its design size (see `CarouselDots.vue`, `ProductPurchasePanel.vue`). Inline
  links inside a sentence are exempt (WCAG 2.5.5).
- **`items-start` on a `flex-col` is a horizontal instruction.** It collapses
  each child to its content width and left-aligns it. That is usually harmless —
  most of our stacked sections are left-aligned anyway, or their children carry
  `w-full` — but it silently breaks any child that centres its *own* contents,
  because each one then centres inside a different width. If a stacked block is
  meant to look centred, use `items-stretch` and put the row alignment behind the
  breakpoint that makes it a row: `items-stretch sm:items-start`. This bit
  `ValueProps`; a sweep of all seven routes at 375px found no other instance,
  and the remaining `flex-col items-start` hits (footer columns, category pills,
  the blog share rail, `BrandButton`) are all correctly left-aligned or
  intrinsically sized.
- **Run `npm run check:responsive` before you push layout changes.** It needs a
  `npm run build` first, and it is a diagnostic, not a snapshot suite — "no
  overflow" is not "reads well", so still look at 768 and 1440 yourself.
- **Overlays use `useBodyScrollLock`**, and the z-scale in `layouts/default.vue`.
- **Section padding is `.page-gutter` + `.section-y`, never ad hoc.** Defined in
  `frontend/assets/css/main.css`. A full-width section takes both. If a design
  calls for a narrower column, keep the gutter and constrain the *content* with
  `mx-auto max-w-[Npx]` — outer padding is not a measure. The only exceptions
  are deliberate full-bleed elements (marquee, edge-to-edge imagery) and the app
  chrome in `components/layout/`.
- **Components are auto-imported by directory prefix** — `components/about/HeroSection.vue`
  is `<AboutHeroSection />`, `components/common/BrandButton.vue` is
  `<CommonBrandButton />`.
- **GSAP is client-only, always.** Wrap in `<ClientOnly>` / `onMounted` and
  never touch `window`/`document` during SSR. Content must be readable before
  any animation runs.
- **Prose vs structured UI decides where a page lives.** Content owned by a
  lawyer or a support lead goes through the CMS `[slug]` template
  (`components/content/PolicyArticle.vue`, backed by `usePageContent`); anything
  with a table, grid, form or directory gets its own `.vue` file. `/help` is
  bespoke for exactly this reason — it is a directory of topics, not an article.
- **"Inert by design" has one shape — follow it.** When the UI is ready and the
  endpoint is not: one function, a ~600ms simulated wait so the loading state is
  real, a `<CommonInlineNotice>` naming the missing endpoint, and a header
  comment listing what to change when it lands. **No `$fetch` in that path** —
  a raw 404 is worse than an honest explanation. See `pages/account/login.vue`
  and `components/checkout/PaymentStep.vue`.
- **`usePageContent` is the only place the draft decision is made.** Do not
  re-derive "is this approved?" in a page, and do not remove `<ContentDraftNotice>`
  to make a page look finished. `approved: true` in `utils/policyContent.ts` is
  only for text taken from GOLD_COAST_TOKOTA.md. A page showing unreviewed legal text without that
  banner is the failure mode the `pages.is_draft` column exists to prevent.
- **`<CommonInlineNotice>`, not `Toast.vue`.** The toast still has no placement,
  no region in the layout and no consumer (issue #10). An in-flow notice needs
  none of that resolved.
- **`placeholder: true`** in `utils/navigation.ts` marks a link whose
  destination is a stand-in, not a real page. Grep it before assuming a route
  exists.
- **Commits and PRs carry no AI attribution** — no AI as commit author, no
  `Co-Authored-By` trailers, no "Generated with …" lines in PR descriptions.
  Backend work goes `feat/backend` → `dev` → `main`. See `CLAUDE.md`.

---

## Keeping this file current

Update it in the same change that alters the code — not afterwards. Each time:

1. Bump **Last updated** and **Last commit on `main`**.
2. Add a dated entry at the top of **Recent changes**: what was built, what was
   fixed, and any judgment call a teammate would otherwise have to reverse-engineer.
3. Move anything finished out of **What is left to do**.
4. Add or clear rows in **Known issues and open decisions** — especially
   anything waiting on a human decision.

Keep entries specific enough to act on. "Updated the header" helps nobody;
"header `isActive()` ignored the hash, so two tabs underlined at once" does.

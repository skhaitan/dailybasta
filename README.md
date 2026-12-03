# DailyBasta and The Daily Sprout

Two products for families, built on one server.

- **DailyBasta** collects a child's homework from the school's online portal every school day and prints it on the family's Wi-Fi printer, by itself, at the time the parents choose.
- **The Daily Sprout** writes a short, fact-checked newspaper for children every morning, in three age bands, and sends it to the family's printer before breakfast. It also works as a website and a phone app.

**Live:** [the-dailysprout.com](https://the-dailysprout.com) · [dailybasta.com](https://dailybasta.com)
**Code:** private, because these are products I sell. I'm happy to walk a reviewer through the code or give temporary read access on request.

![The Daily Sprout](docs/sprout-site.jpg)

## DailyBasta: homework, printed at home

- **Fetches homework by itself.** Through the afternoon, a headless browser (Playwright) signs in to the school portal with the parent's saved login and collects worksheets, notes and assignment links. Late uploads are picked up on later runs.
- **Prints from the family's phone.** The iPhone and Android apps find printers on the home Wi-Fi (Bonjour on iOS, NSD on Android) and print straight to them over IPP, so it works with almost any AirPrint or Mopria printer. The server hands each print job to one phone at a time, so nothing prints twice.
- **Is careful with school accounts.** School passwords are encrypted with a key derived from the app secret and never appear in logs. A wrong password stops after one attempt, so the school account never gets locked.
- **Handles subscriptions.** App Store and Google Play subscriptions go through a native billing plugin, with server-side checks of who is entitled to runs.
- **Has an operator dashboard** for runs, print status and notifications.

## The Daily Sprout: a newspaper for children

- **Writes three editions a day,** for ages 5–7, 8–10 and 11–13. An AI writer picks recent stories and writes each one from a single source article, in the right length and vocabulary for the age band.
- **Fact-checks every story.** A second, strict pass checks every sentence against the source article. A story that fails gets one rewrite and is dropped if it fails again. The source is printed on the page and kept in an audit log.
- **Lays out a real paper.** Two printable pages with a photo from Wikimedia Commons (credited), words to know, a quiz, puzzles, a daily affirmation and fact, and a weekly tongue twister.
- **Delivers before breakfast.** Editions are written overnight and emailed as a PDF to the family's printer email address (HP ePrint and similar) or to a parent, by 6 AM local time.
- **Has its own site and app.** Parents log in with an email code, add children by age band and choose a plan. The phone app wraps the same account screens, with a native print plugin.

| A printed edition, page 1 | Page 2 |
|---|---|
| ![Page 1](docs/paper-page-1.jpg) | ![Page 2](docs/paper-page-2.jpg) |

| The Daily Sprout on a phone | DailyBasta setup |
|---|---|
| <img src="docs/sprout-phone.jpg" width="320" alt="The Daily Sprout on a phone"> | ![DailyBasta setup](docs/dailybasta-setup.jpg) |

## How it's built

- **Server:** TypeScript on Node 20 with Fastify, Postgres through Drizzle ORM, and Zod validation. Playwright runs the school-portal jobs. A scheduler runs each family's fetch and print at the times they chose.
- **Apps:** React screens built with Vite and wrapped with Capacitor for iOS and Android, plus two native plugins I wrote: a printer plugin (Swift and Kotlin: printer discovery and IPP printing) and a billing plugin (StoreKit and Google Play Billing).
- **Newspaper pipeline:** story selection, writing and fact-checking through the Gemini API (with Claude as a fallback), PDF layout, and email delivery through Resend.
- **Quality checks:** typecheck, a server test suite, a script that walks every app screen and link, and a check that fails the build if any unfinished placeholder text is left.
- **Deploy:** GitHub Actions checks every merge to main and deploys it to Docker containers on my own Linux server behind Nginx with HTTPS.

## Stack

TypeScript · Node.js · Fastify · PostgreSQL · Drizzle · Playwright · React · Vite · Capacitor · Swift · Kotlin · StoreKit · Google Play Billing · Gemini API · Anthropic API · Resend · Docker · GitHub Actions

## My role

I designed and built both products: the server, the school-portal runs, the phone apps and native plugins, the newspaper pipeline, and the deployment.

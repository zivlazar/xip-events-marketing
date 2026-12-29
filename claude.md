# XIP Events project decisions

Last updated: 29 December 2026

## Product positioning

- The product is called **XIP Events**.
- XIP Events is a tool and a solution, not an events agency.
- The core description is: one place to run your festival.
- The product combines an internal live messaging board, a private festival social network, visitor coordination tools, and AI help for visitors. Do not claim footfall or visitor movement: XIP Events does not measure either.
- The initial audience is independent and cost-conscious festivals that cannot afford complex enterprise systems.
- Present the product as priced for independent festivals, with room to grow. Write in plain, relatable British English, with no slogans that sound American (owner, 29 December 2026).
- Avoid generic agency language, exaggerated claims, and slogans such as “Good enough isn’t our thing.” Keep copy factual and product-led.

## Website narrative

The one-page site follows this order:

1. The problem — festival communication is split across social media, WhatsApp, printed signs, event apps, radio, and staff coordination.
2. The solution — one private, live network for organisers, venue teams, and visitors.
3. Why it’s different — affordable entry for independent festivals and modular scalability for larger, multi-venue festivals.

The hero title is:

> Who is this band? Where are my friends?

The visible solution feature cards cover live messaging, private social networking, visitor coordination, AI help, underused locations, time-based venue promotions, ad-hoc or invite-only events, and brand-awareness promotions.

## Packages page

- `packages.html` compares Basic, Standard and Advanced. Do not publish prices on the website (owner, 29 December 2026).

## Brand system

- Ink: `#151515`
- Cream: `#F8F3E7`
- Lime: `#D9F238`
- Cyan: `#31D4D0`
- Pink: `#F05A9D`
- Orange: `#FF8A36`
- Blue: `#4A78F5`
- Red: `#D94343`
- Headings: Bricolage Grotesque Bold
- Body and buttons: Manrope Regular

## Hosting and repository

- Repository: `https://github.com/zivlazar/xip-events-marketing`
- The repository is public.
- GitHub Pages publishes from the `main` branch and root directory.
- `CNAME` contains `xipevents.com`.
- The site is intended to be hosted on GitHub Pages, independently from the other XIP Events project.
- The separate contact server is intended to run on Render’s free web service, independently from the website and from the unrelated Vercel project.
- Spaceship remains the DNS provider. The nameservers are `launch1.spaceship.net` and `launch2.spaceship.net`.
- Required GitHub Pages DNS records are four apex A records for GitHub Pages and a `www` CNAME to `zivlazar.github.io`.
- After the Render service is deployed, the `api` DNS record must point to its Render hostname.
- The canonical, sitemap, and social metadata currently assume `https://xipevents.com/`. Update these if the public domain changes.

## Images

- `assets/hero-festival-scan.jpg` is the hero image: a festival visitor scanning a QR code.
- `assets/visitor-phone-ui-optimized.jpeg` is the product screenshot used in the solution section.
- The hero image is prioritized for loading and both images have descriptive alt text and dimensions.

## Contact form

- The GitHub Pages frontend submits the form as JSON to the separate Node contact server at `https://api.xipevents.com/api/contact`.
- The contact server sends through Resend to `hello@xipevents.com`; the Resend API key and recipient address remain server-side.
- The server must be deployed separately to a Node-compatible host with `RESEND_API_KEY`, `RESEND_FROM_EMAIL`, and `ALLOWED_ORIGINS` environment variables.
- `render.yaml` is the deployment configuration for the separate contact server; the site must not be moved back to the unrelated Vercel project.
- `RESEND_FROM_EMAIL` must use a sender domain verified in Resend.
- The email address is not displayed in visible page content.
- The form fields are: name (required), organisation or festival name (required), email (required), phone number (optional), and message (required).
- The button label is `Send`.
- The server validates input, applies a basic in-memory rate limit, restricts browser origins, and supports a honeypot field for basic spam filtering.

## Content updates

- The problem section keeps the fragmented communication channels as plain labels without outlined boxes.
- Avoid repeating the independent-festival and multi-venue positioning sentence in the platform cards.
- The platform feature cards should not show numeric prefixes.
- The platform feature list should make the product capabilities visible: live updates, visitor friend-finding, activity discovery, underused locations, time-based discounts, ad-hoc or invite-only events, and relevant brand-awareness promotions.

## SEO decisions

- The page title is `XIP Events | Festival communication and visitor coordination`.
- The meta description uses the product category and core features without keyword stuffing.
- The page includes `robots.txt`, `sitemap.xml`, canonical metadata, Open Graph/Twitter metadata, and JSON-LD for Organization, WebSite, and SoftwareApplication.
- The page includes a visible FAQ section for factual long-tail queries.
- Internal links use descriptive anchor text between the problem, solution, differentiation, FAQ, and contact sections.
- After launch, verify the public domain in Google Search Console and submit `/sitemap.xml`.

## Working conventions

- Keep the public website static and dependency-free; the contact server is a deliberately separate Node service.
- Preserve the one-page structure unless there is a clear SEO or product reason to add separate pages.
- Keep future copy factual, specific, and centred on what the product does.
- Run `node --check script.js`, `node --check server/index.js`, and `git diff --check` before committing.

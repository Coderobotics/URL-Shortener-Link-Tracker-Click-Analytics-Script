# URL Shortener, Link Tracker & Click Analytics Script

Link Tracker & URL Shortener is a branded URL shortener and link analytics platform built with Laravel 13, Livewire 4, Alpine.js, Tailwind CSS 4, PHP 8.3+ and MySQL 8+/MariaDB 10.4+. Coderobotics sells it with full source code, with no encryption and no domain limits. Users can create short links with automatic codes or custom aliases, organise them into folders and tags, and track total and unique clicks by country, city, referrer, device, browser, OS and language. Reports include an hour-by-weekday heatmap and a real-time live feed powered by Laravel Reverb, Pusher or Ably. The platform also includes a UTM campaign builder with a revenue leaderboard, conversion tracking by pixel, postback or JavaScript, A/B and weighted link rotation with device and country targeting, and password, expiry and click-limit controls. It also offers QR codes, CSV bulk shortening and export, a Sanctum REST API, Google sign-in, support tickets, a Help Center and privacy-friendly tracking that never stores visitor IP addresses. Free, Pro and Agency membership plans are billed through Stripe and PayPal subscriptions, and everything is managed from a full admin panel. Link Pro installs as a PWA with share-to-shorten and suits entrepreneurs launching a link SaaS, marketing agencies, affiliate marketers, brands and developers.

<img src="https://www.coderobotics.com/frontend/assets/icon/link-tracker-url-shortener-advanced-analytics-php-script.jpg">

Link Pro is a branded URL shortener and link analytics platform built with Laravel 13, Livewire 4, Alpine.js and Tailwind CSS 4. It tracks clicks in real time with reports by country, city, device, browser, OS, referrer and language, and also handles UTM campaigns, conversion tracking and smart link rotation. Marketers, agencies and SaaS founders can run it as their own link management business, with membership plans billed through Stripe and PayPal. It installs as a Progressive Web App and comes with full source code, no encryption and no domain limits.

Link Pro is a branded URL Shortener, Link Tracker & Click Analytics SaaS Platform (Laravel PWA). Long, untracked links make it hard to tell which campaigns, channels and audiences bring in clicks and sales. Link Pro turns every URL into a short, branded link and records where each click came from. You get detailed reports, a real-time live feed, conversion and revenue tracking, and a campaign leaderboard. Since it ships with Free, Pro and Agency membership plans and recurring Stripe and PayPal billing, you can launch it as your own subscription-based link management SaaS.

What You Get
 
Short Links – Automatic codes or custom aliases, with titles, notes, folders and tags to keep every link organised
Click Analytics – Total and unique clicks, countries, cities, referrers, devices, browsers, OS and languages, an hour-by-weekday heatmap and date-range reports
Real-Time Live Click Feed – Live updates through Laravel Reverb, Pusher or Ably via Laravel Echo. Without one, the feed refreshes every 20 seconds.
Conversion Tracking – Image pixel, server postback (lp_cid click ID) or JavaScript snippet, with revenue tracking and protection against counting the same order twice
UTM Campaign Builder & Leaderboard – Build UTM-tagged links and rank each utm_campaign by clicks, conversions and revenue
Smart Rotation & Targeting – A/B split, weighted rotation, and device and country targeting
Link Controls – Password protection, expiry dates, maximum-click limits and fallback URLs
QR Codes – PNG or SVG with custom colours. QR scans are counted separately from link clicks.
Bulk Shortening – Paste URLs or upload a CSV, up to 200 links per batch
CSV Export – Export clicks and links for offline reporting
Privacy-Friendly Tracking – Bot filtering and Do-Not-Track handling. Visitor IP addresses are never stored.
Free Local GeoIP – Country and city reports from a local MaxMind GeoLite2 database, refreshed weekly, with no paid API calls
REST API – Personal access tokens (Laravel Sanctum) to create, update, delete and get stats for links, with a per-user rate limit
Membership Plans & Recurring Billing – Free, Pro and Agency plans with feature limits, billed through Stripe Checkout and PayPal Subscriptions. Lapsed subscriptions drop back to Free automatically.
User Accounts – Google sign-in (Laravel Socialite), email verification, password reset, support tickets, a Markdown Help Center and abuse reports
Powerful Admin Panel – Dashboard, users (edit, ban, sign in as user), links, plans, payments and subscriptions, tickets, Help Center, reports and settings, all managed without code changes
PWA with Share-to-Shorten – Install prompt, offline screen, app shortcuts, sharing from the phone share sheet to shorten a link, and a dark "Signal" theme with a light mode

Why This Platform?
 
You get the complete, unencrypted source code with no domain limits, so you own the platform and can rebrand, customise and host it wherever you like. There are no monthly SaaS fees and no vendor lock-in.

Ready-to-sell SaaS with three membership plans; prices, limits and features are editable from the admin panel
Stripe and PayPal recurring billing built in; products and prices are created automatically
Privacy-first tracking: visitor IP addresses are never stored
Free local GeoIP database, so geo reports involve no paid API costs
Real-time analytics through self-hosted Reverb, or through Pusher or Ably
Installable PWA with share-to-shorten on Android
Most settings are managed from Admin ? Settings; API keys and secrets are stored encrypted in the database

Perfect For
 
Entrepreneurs launching a branded URL shortener SaaS
Digital marketing agencies tracking client campaigns
Affiliate marketers measuring clicks, conversions and revenue
Businesses and brands that want their own branded short links
Social media managers and content creators
E-commerce stores tracking campaign performance
Developers who need link shortening through a REST API

Tech Stack
 
Laravel 13
Livewire 4
Alpine.js
Tailwind CSS 4
PHP 8.3+
MySQL 8+ / MariaDB 10.4+
Laravel Sanctum (REST API)
Laravel Socialite (Google sign-in)
Laravel Reverb / Pusher / Ably via Laravel Echo
Stripe Checkout & PayPal Subscriptions
MaxMind GeoLite2
Progressive Web App (PWA)

Prerequisites
 
PHP 8.3 or newer with bcmath, ctype, curl, fileinfo, gd, intl, mbstring, openssl, pdo_mysql, tokenizer, xml and zip extensions
MySQL 8+ or MariaDB 10.4+ (SQLite is not supported)
Composer 2
Apache (mod_rewrite, AllowOverride All) or Nginx, with the document root pointed to the public/ folder
HTTPS in production (required for the PWA and secure cookies)
A cron job running php artisan schedule:run every minute
Node.js 20+ (only if you change CSS or JS)
Optional: Supervisor to keep Laravel Reverb running for real-time updates
Works on a VPS, on shared hosting (cPanel with Terminal) or locally (XAMPP / WAMP / Laragon)

Frequently Asked Questions - Link Pro
 
What is Link Pro?
Link Pro is a branded URL shortener and link analytics platform built with Laravel 13, Livewire 4, Alpine.js and Tailwind CSS 4. It creates short links, tracks every click and includes membership plans with recurring billing, so you can run it as your own link management SaaS.
What click analytics does Link Pro provide?
It shows total and unique clicks, countries, cities, referrers, devices, browsers, operating systems and languages. It also has an hour-by-weekday heatmap and date-range reports, and you can export clicks and links to CSV.
Does it show clicks in real time?
Yes. The live click feed works with Laravel Reverb (self-hosted), Pusher or Ably through Laravel Echo. If you don't set up real-time broadcasting, the feed refreshes every 20 seconds.
How does conversion tracking work?
You can track conversions in three ways: an image pixel on the thank-you page, a server postback using the lp_cid click ID, or a JavaScript snippet. Each method can record revenue, and a ref value prevents the same order from being counted twice.
Can I run UTM campaigns and compare their performance?
Yes. The built-in UTM campaign builder tags your links, and the campaign leaderboard shows clicks, conversions and revenue for each utm_campaign.
What link controls and smart rotation options are available?
Links can have password protection, expiry dates, maximum-click limits and fallback URLs. Smart rotation supports A/B split, weighted rotation, and device and country targeting.
Does it generate QR codes?
Yes. You can download QR codes as PNG or SVG with custom colours. QR scans are counted separately from link clicks.
Can I shorten many links at once?
Yes. On plans that include bulk shortening, you can paste URLs or upload a CSV, up to 200 links per batch.
Can I sell subscriptions with this script?
Yes. It comes with Free, Pro and Agency plans, and you can edit their prices, limits and features in Admin ? Plans without touching code. Recurring billing runs through Stripe Checkout and PayPal Subscriptions, and users drop back to the Free plan when a subscription lapses.
Is visitor tracking privacy-friendly?
Yes. Visitor IP addresses are never stored. The platform also filters bots and can respect Do-Not-Track, both configurable in Admin ? Settings.
Do country and city reports need a paid API?
No. Geo reports use a free local MaxMind GeoLite2 database. You paste a free licence key in the admin panel and download the database, and the scheduler refreshes it weekly.
Is there a REST API?
Yes. Users on a plan with API access (Agency by default) can create personal access tokens powered by Laravel Sanctum. The API can list, create, update and delete links and fetch link stats. The admin sets the rate limit.
Does Link Pro work as a mobile app?
Yes. It installs as a Progressive Web App with an install prompt, an offline screen and app shortcuts. On Android, sharing a URL from any app to Link Pro opens the shorten form with the URL already filled in.
What are the server requirements?
You need PHP 8.3+ with the common extensions, MySQL 8+ or MariaDB 10.4+, Composer 2, Apache or Nginx, HTTPS in production and a cron job. It runs on a VPS, on cPanel shared hosting with Terminal access, or locally on XAMPP, WAMP or Laragon.
Is the source code encrypted or domain-locked?
No. You receive the complete source code with no encryption and no domain limitations, so you can customise it freely.
How soon will I receive the product after payment?
You will receive your download link as soon as possible, typically within 1–2 hours of payment verification on working days (Monday–Friday) and within 2–4 hours on weekends (Saturday–Sunday).
What support and updates are included?
You get unlimited email support and free updates for one year. Installation is not free; we charge $5 to $10, depending on the software's complexity and criticality.
What does the license allow?
A regular license permits use in a single project, for personal or commercial purposes, by you or on behalf of a client. Reselling the item, on its own or as part of a project, is prohibited, and distributing the source files is not allowed.

For live demo & Download link:
https://www.coderobotics.com/product/url-shortener-link-tracker-click-analytics-script

## Marixon Ong

Operations and automation, based in the Philippines.

I build the systems that keep small businesses running: API automations, payroll and invoicing pipelines, CRM cleanup, and WordPress and WooCommerce plugins. Most of my work starts as a manual process someone does every week and ends as a script with a dry run, a log and an undo.

### Recent work

* **Payroll and invoicing pipeline** for a labour hire business. Timesheets and clock data in, pay rules applied for 27 clients, draft pay runs and invoices out through the Xero Payroll and Accounting APIs. 52 Python scripts, about 25,500 lines, with more than 2,000 automated tests and scheduled jobs on GitHub Actions.
* **Worker onboarding** for the same business. A 9 step web form and an admin site on Supabase (Postgres). Approved workers are created in Xero through the API, with no retyping.
* **Worker phone app** built with Capacitor and Supabase: clock on and off with location and selfie, QR codes, shift approval and incident reports. The Android version is tested on a real phone. The iPhone version passes its tap tests on simulated iPhones. Not in a store yet.
* **GoHighLevel CRM tooling** across four sub accounts. About 14,800 contact updates with 0 failures, duplicate and Do Not Call scans over 80,000+ contacts, state field filled on about 47,600 contacts from phone area codes.
* **WordPress and WooCommerce plugins** for an online shop, about 52,600 lines of PHP, JS and CSS. Live: a filterable catalogue, cart and checkout, a customer purchases area, protected downloads, login pages, cookie consent by country, media replace and account merge with undo. Installed and preparing for launch: event tickets with invoices and certificates, and team licences.
* **Page speed monitoring**: a WordPress plugin that runs Google PageSpeed tests every day and emails a report.
* **HTML email**: customer emails, plus 20 WooCommerce order email templates reworked from an open source plugin and compared across 1,976 generated emails. The order templates are tested, not live yet.
* **Safe bulk writes** to a WooCommerce shop and a project board. Every change planned, approved by hash, verified by read back and logged. Over 1,700 approved runs.

### Repos

| Repo | What it shows |
| --- | --- |
| [safe-api-writer](https://github.com/marixonnnnn/safe-api-writer) | Plan, dry run, approve by hash, drift check, kill switch, read back verify for any REST API |
| [xero-payrun-builder](https://github.com/marixonnnnn/xero-payrun-builder) | Timesheets to award rules to Xero draft timesheets and invoices |
| [ghl-contact-tools](https://github.com/marixonnnnn/ghl-contact-tools) | GoHighLevel duplicate, DNC and state scans with dry run, retries and undo |
| [wc-account-merge](https://github.com/marixonnnnn/wc-account-merge) | WooCommerce plugin to merge duplicate customer accounts, with undo |
| [gps-clock-in-demo](https://github.com/marixonnnnn/gps-clock-in-demo) | Demo app: clock on and off by location, offline queue, server side checks in Postgres |
| [html-email-templates](https://github.com/marixonnnnn/html-email-templates) | Four responsive HTML emails with a build script and an automated checker |
| [wp-pagespeed-monitor](https://github.com/marixonnnnn/wp-pagespeed-monitor) | WordPress plugin for daily PageSpeed tests, history and drop alerts |
| [time-adjustment-automation](https://github.com/marixonnnnn/time-adjustment-automation) | GoHighLevel form submissions to Clockify time adjustments |

### Tools

* **Code:** Python, PHP, JavaScript, SQL (Postgres on Supabase), HTML and CSS, Capacitor, pytest, Git, GitHub Actions
* **APIs:** Xero (Payroll AU, Accounting, OAuth2), GoHighLevel, WooCommerce REST, monday.com GraphQL, Google Sheets and Drive, Google PageSpeed Insights, Clockify
* **Platforms:** WordPress, WooCommerce, Elementor, Shopify, GoHighLevel, HubSpot, Klaviyo, n8n, Zapier
* **Ops:** payroll and timesheets, accounts receivable and payable, SPF, DKIM and DMARC setup

### Contact

marixonnn@gmail.com

# Awesome-Online-Invoicing

# Top Online Invoicing Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Invoice Creation, Recurring Billing & Self-Hosted Invoicing Engines*  
**Last updated: March 2026**

This repository tracks notable **SaaS platforms** and **open-source projects** for **Online Invoicing**. These tools help businesses create, send, and track invoices—handling recurring billing, payment collection, reminders, and client portals—so revenue flows without manual chasing.

**Examples** include Xero, FreshBooks, QuickBooks Online, Wave, Zoho Invoice, Invoice Ninja, Stripe Invoicing, Harvest, HoneyBook, Bonsai, and their open-source equivalents (the category leaders and notable projects).

**Open-source emphasis**: This category has a **genuine open-source presence**, led by **Invoice Ninja**—a source-available (Elastic License v2) invoicing platform with self-hosting, Android app, and WordPress plugin integration . **Invoiced** offers a self-hosted invoicing system storing data as human-readable TOML files with Git audit trails . **Fincas** provides a Django-based commerce platform with invoicing, double-entry ledger, and Stripe integration . The gap versus SaaS is **managed payment processing and tax compliance**—Invoice Ninja requires you to connect your own payment gateways , while Stripe Invoicing and Zoho Invoice bundle processing and collections.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saas-hosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Zoho Invoice](https://www.zoho.com/invoice/)**  
  **100% free cloud-based invoicing** with no paid tier—invoicing, estimates, time tracking, expenses, client portal, and payment collection . **Limits**: 500 invoices/year and effectively 1–2 users; a third person who raises or approves invoices forces a move . **No double-entry ledger**—it is invoicing software, not accounting . **Best for**: solo consultants and two-person firms under 500 invoices/year wanting zero cost.

- **[Xero](https://www.xero.com/)**  
  **Unlimited users on every plan**—no per-seat charges . **US pricing (Nov 2026)**: Early **$27/month** (20 invoices, 5 bills), Growing **$59/month** (unlimited invoices), Established **$97/month** . **Strength**: automation-rated highest among popular tools—automated bank feeds, recurring invoicing, and integrations . **Limitation**: time tracking requires an add-on app . **Best for**: firms where multiple people (partners, bookkeepers, admin) need access without per-seat fees.

- **[FreshBooks](https://www.freshbooks.com/)**  
  **Best invoicing experience in its bracket**—clients find invoices clearer and chasing payment is easier . **Critical limitation**: **metered by billable clients**—Lite **$23/month for 5 clients**, Plus **$43 for 50**, Premium **$70 for unlimited**; each extra user **$11/month** . **No inventory at any tier** . **Best for**: consultancies with a short client list billing the same retainer clients often—under the client cap, the experience is genuinely better.

- **[QuickBooks Online](https://quickbooks.intuit.com/)**  
  The US bookkeeping default. **Pricing**: free for 1 user; **$85/month for 3 users** . **Best for**: businesses whose accountant works in QuickBooks—familiarity has a dollar value.

- **[Wave](https://www.waveapps.com/)**  
  **Starter free** with unlimited invoices, estimates, bills, and **genuine double-entry accounting**—removes Zoho Invoice's 500-invoice ceiling at $0 . **Pro from $19/month** adds admin/editor/viewer roles, removes branding, and imports bank lines via Plaid . **Limitation**: payment processing at **2.9% + $0.60** is the business model; no inventory or project costing; single-user focus . **Best for**: sole traders past the invoice cap wanting real accounting at no cost.

- **[Stripe Invoicing](https://stripe.com/invoicing)**  
  **Two separate fees**: Invoicing fee (**0.4% on Starter, 0.5% on Plus** per paid one-time invoice) **plus** payment processing (2.9% + $0.30 domestic cards; +1.5% international; +1% currency conversion) . **Critical insight**: Generating the invoice in free Zoho Invoice and using Stripe only as payment gateway avoids the separate Invoicing fee—on a $1,000 invoice, **$29.30 vs. $33.30** . **Where Stripe wins**: everything in one payment dashboard—invoices, collection, reporting, reconciliation . **Best for**: teams wanting invoices and payments in one Stripe environment; not the cheapest invoicing layer.

- **[Harvest](https://www.getharvest.com/)**  
  **Time tracking with invoicing**—tracked hours flow straight into invoices with rates already set; uninvoiced amounts highlighted; clients pay online via Stripe, PayPal, or bank transfer; automatic overdue reminders; recurring invoices and retainers . **Fall 2026 additions**: **Time Off** management with accrual rules, **Gusto integration** for payroll, **Peppol-ready e-invoices** for Belgium/France/Germany/Netherlands/Denmark, and **Harvest AI** in beta for querying projects/time/budgets/invoices . **Best for**: service businesses wanting time tracking and invoicing in one workflow.

- **[HoneyBook](https://www.honeybook.com/)**  
  **Clientflow platform** for service providers—invoices, proposals, contracts, online scheduling, and payments in one place . **Pricing**: Starter **$29/month billed annually** ($36 monthly), Essentials **$49/month** ($59 monthly), Premium **$109/month** ($129 monthly) . **Key features**: unlimited clients/projects on all plans, **HoneyBook MCP** for AI assistant access (free to all members), **pass processing fees to clients** (US smart files only), AI call recording and summaries (paid add-on from $8/month) . **Limitations**: Starter has no workflow automations and only basic reporting; Essentials caps at 2 team members; Premium has no phone support . **Best for**: event and service professionals wanting client management and invoicing unified.

- **[Bonsai](https://www.hellobonsai.com/)**  
  **Freelancer and agency business management**—invoicing, proposals, contracts, time tracking, expenses, and accounting integrations . **Pricing (annual)**: Basic **$9/user/month**, Essentials **$19/user/month** (adds invoices & payments, proposals & contracts), Premium **$29/user/month** (adds profit/productivity reports, QuickBooks/Xero/Zapier integrations), Elite **$49/user/month** (adds custom permissions, timesheet locking, expense markup) . **Best for**: freelancers and agencies wanting invoicing bundled with proposals, contracts, and time tracking.

## Open-Source GitHub Projects

- **[Invoice Ninja](https://github.com/invoiceninja/invoiceninja)**  
  **Source-available (Elastic License v2) invoicing platform** with self-hosting on any plan (free) or hosted at invoicing.co (Pro/Enterprise required for WordPress plugin connection) . **Free plan**: **5 clients**, unlimited invoices, 4 templates, online payments, time tracking, projects/Kanban, expenses, client portal . **Pro/Enterprise**: unlimited clients, all 11 templates, remove Invoice Ninja branding, Gmail/Microsoft/custom SMTP, automatic late-payment reminders, reports, up to 100 users (Enterprise) . **Android app**: source-available, syncs with desktop/web, works with self-hosted servers . **WordPress plugin**: connects site to Invoice Ninja server (self-hosted or hosted), adds store/products/checkout blocks, guest checkout, customer account portal, quote requests, subscriptions, and WooCommerce invoicing . **Best for**: businesses wanting a self-hosted invoicing platform with mobile apps and WordPress store integration.

- **[Invoiced (mpdroog/invoiced)](https://github.com/mpdroog/invoiced)**  
  **Self-hosted invoicing and hour registration system** for freelancers and small businesses (Go backend, React/TypeScript frontend) . **Key design**: **all data stored as human-readable TOML files** on your filesystem—no database lock-in, editable with any text editor; **built-in Git audit trail**—every change committed to a local Git repository with full version history and optional remote sync . **Features**: hour registration with invoice conversion, PDF invoice generation with **UBL XML export**, multi-entity support, **CAMT053 bank statement import** for payment matching, VAT handling for NL/EU/international, quarterly tax summaries . **Best for**: freelancers wanting data ownership with human-readable files and Git-based audit trails.

- **[Fincas](https://pypi.org/project/fincas/)**  
  **Open-source (MIT) commerce and back-office platform** on Django—quotes, orders, invoicing, double-entry ledger, inventory, purchasing, CRM, and REST API . **Invoicing features**: sales invoices, payments through **pluggable gateways (Stripe and manual included)**, coupon codes, price lists with customer-tier breaks, tax rates, PDF generation via WeasyPrint . **Critical limitation**: **one company per instance**—system check refuses a second Company; each entity needs its own deployment . **Status**: actively maintained, beta . **Best for**: developers wanting an open-source Django foundation with invoicing and double-entry accounting.

### Additional Strong Open-Source Options

- **Invoice Ninja WordPress Plugin** — Connects WordPress sites to Invoice Ninja servers for store, checkout, and customer portal functionality .
- **Invoice Ninja Android App** — Source-available Android app with offline-first sync, works with self-hosted servers .

**Frameworks for building custom systems**: For a **self-hosted invoicing platform with mobile apps and WordPress integration**, **Invoice Ninja** is the most complete option—free plan covers 5 clients, Pro/Enterprise adds unlimited clients and reporting . For **data ownership with human-readable files and Git audit trails**, **Invoiced** stores everything as TOML files with automatic Git commits . For a **Django-based commerce platform with invoicing and ledger**, **Fincas** provides double-entry accounting and Stripe integration—accepting one company per instance . **No open-source project bundles payment processing** the way Stripe Invoicing or Zoho Invoice do—you connect your own gateways.

## How to Contribute

1. Fork the repo.
2. Add/edit entries in `README.md` (follow existing format).
3. Include: name, link, 1–2 sentence description, and whether it's SaaS or open-source.
4. Submit PR with a short explanation.

Star the repo if you find it useful!

## Disclaimer

- This is a **community-curated** list — not exhaustive and not an endorsement.
- **Invoicing vs. accounting vs. clientflow are distinct**: Zoho Invoice, FreshBooks, and Stripe Invoicing are **invoicing tools**—they create and send invoices. Wave and Xero are **accounting platforms**—they include double-entry ledgers. HoneyBook and Bonsai are **clientflow/business management platforms**—they bundle invoicing with proposals, contracts, and client management. These solve different problems and are not interchangeable.
- **Zoho Invoice's free tier has hard caps**: 500 invoices/year and effectively 1–2 users—there is no paid tier to upgrade to, so hitting a cap means switching products . It has **no double-entry ledger**—it is invoicing software, not accounting .
- **Stripe Invoicing charges two separate fees**: 0.4% (Starter) or 0.5% (Plus) **invoicing fee** on top of payment processing (2.9% + $0.30 domestic cards) . Generating the invoice in Zoho Invoice and using Stripe only as payment gateway avoids the invoicing layer fee—$29.30 vs. $33.30 on a $1,000 invoice .
- **FreshBooks meters billable clients, not invoices**: Lite caps at 5 clients, Plus at 50, Premium unlimited—growing your client base forces a plan change regardless of work volume . Each extra user costs $11/month .
- **Invoice Ninja is source-available, not OSI open source**: Elastic License v2—self-hosting is permitted on any plan (free), but hosted connection requires Pro/Enterprise . The WordPress plugin requires a Pro or Enterprise hosted plan, or any self-hosted plan .
- **Fincas is one company per instance**: System check refuses a second Company—multi-entity businesses need separate deployments .

---

**Made for freelancers, small business owners, and developers evaluating online invoicing and billing infrastructure.**  
Let's make invoicing choices more open, fee-transparent, and operationally honest.

# Only-SIM

**Global eSIM management platform for B2B resellers and telecom operators.**

We build the infrastructure that enables companies to sell, manage, and support eSIM connectivity worldwide — under their own brand.

---

## What We Build

### Admin Portal
Back-office platform for operators and resellers to manage the full eSIM lifecycle:
- **Product Constructor** — configure eSIM packages by region, bundle, and tariff
- **Order & Inventory Management** — track purchases and activated eSIMs (ICCIDs)
- **Customer & Company Management** — onboard B2B resellers and their end users
- **Support Tickets** — handle customer requests with AI-assisted chat
- **Analytics Dashboard** — revenue, traffic, and usage metrics
- **White-label Configuration** — branding, colors, and domain settings per reseller

### Retailer Site
Customer-facing storefront automatically branded per reseller. Products configured in the admin portal become available for purchase here.

### Backend API
Shared REST API powering both the admin portal and retailer site. Handles authentication, eSIM provisioning, billing, and integrations with connectivity providers.

### AI Support Bot
Automated assistant for end customers — handles product purchases, balance inquiries, and support queries directly through chat.

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| Frontend | Angular 21 (Zoneless, Standalone, Signals) |
| Language | TypeScript 5.9 |
| UI | CoreUI + Angular Material |
| i18n | English, Hebrew, Russian, Ukrainian |
| Testing | Vitest + Playwright |

---

## Key Concepts

- **Multi-tenant** — each B2B company gets its own branded environment
- **White-label** — full UI/domain customization per reseller
- **Provider-agnostic** — connects to multiple eSIM connectivity providers
- **Role-based access** — Admin, Support, Customer roles with granular permissions

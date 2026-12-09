# Clothing Management System — Software Engineering PBL

**Project:** Loopmex — a wholesale fashion platform connecting garment factories with independent retailers.

This public repository contains the complete Software Engineering Project-Based Learning (PBL) submission materials.

---

## Team Members

| Roll Number | Name |
|---|---|
| 2025DCSBT10692 | M Rajesh |
| 2025DCSBT10693 | M Sai Manikanta |
| 2025DCSBT10694 | M Sai Saketh |
| 2025DCSBT10695 | M Sravan Kumar |
| 2025DCSBT10696 | M Rohitha Reddy |

**Live Project (Deployed on Render):** https://cloth-managment.onrender.com

---

## Repository Contents

| Folder | Description |
|---|---|
| `docs/` | **PBL Project Documentation (Report)** — SRS / project report PDF |
| `presentation/` | **Project Presentation** — 16 slides covering all six SDLC phases. Open `Clothing_Management_System.pdf` to view it directly in GitHub, or download `Clothing_Management_System.pptx` to edit it in PowerPoint |
| `src-snippets/` | **Source Code Snippets** — key frontend files and all database migrations |
| `api-documentation/` | **APIs developed or used** — Supabase Auth, REST tables, RPC functions, payment flow |
| `screenshots/` | **Full-resolution presentation images** — viewable directly in GitHub without downloading |

---

## Visuals

Full-resolution images from the project presentation are available in [`screenshots/`](screenshots/). Click any image to open it in full size:

![Project screenshot 1](screenshots/image19.png)

![Project screenshot 2](screenshots/image8.png)

![Project screenshot 3](screenshots/image10.png)

---

## Project Summary

Loopmex digitises the factory-to-retailer wholesale workflow. It replaces manual order books, spreadsheets and phone calls with a single browser-based platform.

### Problem
New garment factories struggle to reach retailers and present products, wholesale prices and live stock. Manual ordering, inventory, billing and delivery tracking cause errors, stock mismatches and billing disputes.

### Solution
A role-based web application with three distinct portals:

- **Retailer portal** — register/login, browse catalogue, filter by category/fabric/size, view wholesale price and MOQ, add to cart, bulk checkout, view invoices, track delivery, submit enquiries.
- **Factory portal** — manage garments, stock, inventory, retailers, orders, deliveries, invoices, suppliers, fabric inventory and production runs.
- **Admin portal** — a **separate** admin account system for managing staff, roles, permissions and activity logs.

### SDLC Phases Documented
1. **Communication** — stakeholders, requirements and feasibility
2. **Planning** — objectives, technology stack, schedule and risk management
3. **Modeling** — actors, use cases, class model, sequence diagram, database design
4. **Construction** — modules, bulk-order process, billing and the three portals
5. **Testing** — 13 sample test cases including role access and RLS checks
6. **Deployment** — Supabase + Render, migrations, environment variables and launch steps

---

## Technology Stack

| Layer | Technology |
|---|---|
| Frontend | React 18 + TypeScript |
| Styling | Tailwind CSS |
| Build tool | Vite 5 |
| Backend | Supabase (Auth, REST APIs, PostgreSQL functions, RLS) |
| Database | PostgreSQL (Supabase) |
| Icons | Lucide React |
| Payments | Razorpay-style transaction recording (UPI / Cards), with NEFT/RTGS and factory credit |
| Hosting | Render (static web service) |
| Version control | Git / GitHub |

---

## Security Highlights

- Supabase Authentication with confirmed retailer accounts
- Row Level Security (RLS) on all business tables
- Retailer-only purchase enforcement in the `create_order` RPC and an `orders` BEFORE INSERT trigger
- Factory members can manage orders and inventory but **cannot place orders**
- Admin accounts stored in a **separate** `admin_accounts` table, not in `factory_members`
- Server-side price verification — frontend prices are never trusted
- Audit history for stock adjustments

---

## How to Use This Repository

1. Read `docs/Clothing_Management_System_Report.pdf` for the full report.
2. Open `presentation/Clothing_Management_System.pptx` for the project presentation.
3. Review `src-snippets/frontend/` and `src-snippets/database/` for representative source code.
4. Refer to `api-documentation/` for every API and RPC used in the project.

> **Note:** This repository is intended for academic submission. It contains documentation and representative source code, not deployment secrets. Never commit Supabase service-role keys or API secrets.

---

## Submission

Public repository URL: https://github.com/msravankumar123456-hub/se_all_documents

# Hi, I'm Falguni M. Chaudhari 👋

**Senior Odoo Techno-Functional Consultant | Senior Odoo Developer | Technical Lead**  
📍 Rajkot, Gujarat, India | 💼 8+ Years Experience (Odoo 7 – 19) | [LinkedIn](https://www.linkedin.com/in/falgunichaudhari27/) | 📧 falu.chaudhari27@gmail.com

---

### 👨‍💻 About Me
Senior Odoo Techno-Functional Consultant and Technical Lead with **8+ years of end-to-end ERP experience** across **Odoo Community, Enterprise, Online (SaaS), and Odoo.sh (v7 to v19)**. I bridge business process analysis with clean Python/ORM architecture, custom OWL interfaces, third-party API integrations, and multi-company accounting & manufacturing workflows.

- 🏗️ **Technical Leadership:** Experienced in solution design, task planning, code reviews (PEP 8 / Flake8), and mentoring development teams.
- ⚙️ **Core Focus Areas:** Manufacturing (MRP), Multi-Company & Inter-Company Automation, Accounting/FX, Inventory, and Custom API Integrations.
- 🚀 **Open to:** Senior Odoo Developer, Odoo Technical Lead, and Techno-Functional Consultant roles (Remote / Hybrid).

---

### 🛠️ Technical Stack & Expertise

| Category | Technologies & Modules |
| :--- | :--- |
| **Odoo Development** | Python, Odoo ORM, Custom Modules, XML, QWeb Reports, Wizards, Access Rights, Odoo Studio |
| **Frontend & UI** | OWL Components, JavaScript, POS Customization, Product Configurator, Custom Dialogs |
| **Odoo Versions** | Odoo 7, 8, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19 (Community, Enterprise, Online, Odoo.sh) |
| **Functional Modules** | MRP, Inventory, Sales, Purchase, Accounting, CRM, Payroll, HR, Website, E-commerce, POS |
| **Integrations & APIs** | REST APIs, Python Flask, Webhooks, WhatsApp API, Mailchimp, Google Contacts Sync |
| **Database & DevOps** | PostgreSQL, SQL Optimization, OpenUpgrade, Linux/Ubuntu, Nginx, Git, PyCharm |

---

### 🏗️ Selected ERP Architecture Case Studies
*(Note: All case studies below represent high-level architectural designs; client details and proprietary source code are omitted to respect confidentiality.)*

#### 1. Multi-Branch Garment & Custom Tailoring ERP (`Odoo 17 Enterprise`)
* **Challenge:** Standard static Bills of Materials (BOMs) and manual branch tracking caused bottlenecks across multi-stage garment production and external job-work vendors.
* **Solution & Architecture:**
  * Replaced standard BOM calculations with a **dynamic measurement-based engine** factoring in fabric width and pattern rules.
  * Engineered configurable routings across 8 production stages (*Cutting → Washing → Dyeing → Embroidery → Stitching → DTF → Trial → Alteration*) with a **centralized work-order console** to minimize floor-worker license overhead.
  * Built a 6-stage logistics & delivery tracker:
    ```text
    [Bag] ──▶ [Carton] ──▶ [Batch] ──▶ [Branch Transfer] ──▶ [Receive] ──▶ [Customer Delivery]
    ```
  * Integrated external REST APIs for real-time fabric stock validation and automated vendor outsourcing + piece-rate payroll & attendance workflows.

#### 2. Multi-Company Pharmaceutical & Cosmetic ERP (`Odoo 19 Online / SaaS`)
* **Challenge:** Needed seamless automated transactions across 3 separate legal entities (1 manufacturing unit and 2 trading companies) without manual duplicate data entry.
* **Solution & Architecture:**
  * Configured automated inter-company rules and triggers connecting sales, purchasing, and production across entities:
    ```text
    Trading Co. (SO) ──▶ Auto PO ──▶ Mfg Co. (SO & MO) ──▶ Finished Goods Transfer ──▶ Final Delivery
    ```
  * Maintained strict multi-company isolation for accounting ledgers, inventory valuations, and company-specific workflows on Odoo 19 Online.

#### 3. AI-Driven CRM & Sales Forecasting Engine (`Odoo CRM + Python/Flask`)
* **Challenge:** Leadership required predictive pipeline visibility, seasonality forecasting, and deal-risk alerts beyond standard ERP reporting.
* **Solution & Architecture:**
  * Built a secure, token-authenticated REST bridge connecting Odoo CRM/Sales/Project models with an external **Python/Flask** analytics service.
  * Implemented **XGBoost and Prophet** forecasting models to power lead-quality scoring, pipeline risk monitoring, and next-best-action insights.

#### 4. International Accounting & Landed Cost Implementation (`Odoo Enterprise`)
* **Challenge:** Required compliant multi-currency accounting, accurate import valuation, and streamlined expense tracking for an international operation.
* **Solution & Architecture:**
  * Configured double-entry bookkeeping, Chart of Accounts, automated bank reconciliation, and **Foreign Exchange (FX) gain/loss** reporting.
  * Implemented **Landed Cost** workflows to allocate freight and customs duties into product valuation, alongside custom payroll journal automation and petty-cash controls.

---

### 📂 Open-Source Sample Modules *(Pinned Below)*
To demonstrate my coding standards, ORM patterns, and OWL architecture, check out my standalone sample modules pinned below:
1. **`mrp_dynamic_measurement_bom`** — Dynamic BOM consumption calculation based on custom dimensional/width rules.
2. **`odoo_external_api_webhook_sync`** — Secure token-authenticated REST webhook handler with request logging and retry logic.
3. **`owl_workorder_quick_console`** — Lightweight OWL component dashboard for rapid shop-floor work order filtering and completion.

---

### 📫 Let's Connect
* **LinkedIn:** [https://linkedin.com](https://www.linkedin.com/in/falgunichaudhari27/)
* **Email:** [falu.chaudhari27@gmail.com](mailto:falu.chaudhari27@gmail.com)

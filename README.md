# 🧾 InvoiceFlow: GST Invoicing & Payment Tracking

**GST-correct invoices in seconds, and a live view of who owes you money and for how long.**

<p>
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5"/>
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3"/>
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript"/>
  <img src="https://img.shields.io/badge/React_18-20232A?style=flat-square&logo=react&logoColor=61DAFB" alt="React 18"/>
  <img src="https://img.shields.io/badge/PHP_8-777BB4?style=flat-square&logo=php&logoColor=white" alt="PHP 8"/>
  <img src="https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white" alt="SQLite"/>
  <img src="https://img.shields.io/badge/UPI_QR-5F259F?style=flat-square&logo=googlepay&logoColor=white" alt="UPI QR"/>
</p>

InvoiceFlow is a billing tool for Indian small businesses (shops, distributors, agencies, freelancers), similar to
Zoho Invoice, Vyapar or Tally's invoicing. It creates **GST-compliant tax invoices**, prints them as A4 PDFs with a
**UPI scan-to-pay QR code**, records payments and shows exactly **who owes how much and for how long**.

---

## 📸 Screenshots

<p align="center"><b>Dashboard: billed vs collected, receivables ageing and GST collected</b><br/><img src="docs/screenshots/1_dashboard.jpg" alt="InvoiceFlow dashboard" width="100%"/></p>

| Invoices with live payment status | Printable A4 tax invoice with UPI QR |
|---|---|
| ![Invoice list](docs/screenshots/2_invoices.jpg) | ![Tax invoice](docs/screenshots/3_tax_invoice.jpg) |

## ❗ Problem statement
Lakhs of small businesses still make invoices in Word or Excel. This leads to:
- **Wrong GST**: choosing CGST + SGST vs IGST by hand, calculation and rounding mistakes
- **Lost money**: no reminder when an invoice crosses its due date
- **No visibility**: the owner doesn't know total receivables, overdue amounts or GST payable

InvoiceFlow automates the tax logic and turns invoices into a live receivables dashboard.

## ✨ Key features
| Area | Feature |
|---|---|
| GST engine | Automatically applies **CGST + SGST** (same state) or **IGST** (different state) based on the *place of supply*. Supports line-wise discount, 0/5/12/18/28/40% slabs and round-off to the nearest rupee. |
| Invoice builder | Pick saved products to auto-fill HSN, price and GST. Totals, tax split and **amount in words** (Indian lakh/crore system) update live as you type. |
| Numbering | Automatic financial-year invoice numbers, e.g. `SLO/2026-27/0015` |
| Printable invoice | A4 tax invoice with GSTIN, HSN-wise tax summary, bank details, terms, signature block, a **UPI QR code** for the balance and a PAID/CANCELLED stamp. Save as PDF from the browser. |
| Payments | Record full or partial payments (UPI, bank, cash, cheque, card). Status is calculated automatically: **Unpaid → Partial → Paid**, or **Overdue** after the due date. |
| Reminders | One-click payment reminder message (copy for WhatsApp, or open in email) |
| Dashboard | Billed / collected / outstanding / overdue for the financial year, a 6-month billed-vs-collected chart, a **receivables ageing** report (0-30, 31-60, 61-90, 90+ days), **GST collected** (CGST/SGST/IGST) and top clients |
| Validation | **GSTIN format check**, plus the GSTIN must match the state code. IFSC format, HSN 4-8 digits, payment cannot exceed the balance, due date cannot be before the invoice date. |
| Data integrity | Clients with invoices cannot be deleted. Invoices are *cancelled*, never deleted, to keep GST records. Totals are always **recalculated on the server**. |
| Security | Hashed passwords, PHP sessions, prepared SQL statements, escaped output |

## 🏗️ Architecture

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"Inter, Arial, sans-serif","fontSize":"18px","primaryTextColor":"#0f172a","lineColor":"#9ca3af","edgeLabelBackground":"#ffffff"},"flowchart":{"curve":"basis","nodeSpacing":18,"rankSpacing":38,"padding":10,"diagramPadding":4,"subGraphTitleMargin":{"top":6,"bottom":8}}}}%%
flowchart LR
    subgraph USERS["#nbsp;#nbsp;#nbsp;👥 Users#nbsp;#nbsp;#nbsp;"]
        direction TB
        A1["👤 Business<br/>owner"]:::user
        A2["📱 Client<br/>(scans UPI QR)"]:::user
    end

    subgraph FE["#nbsp;#nbsp;#nbsp;💻 Frontend#nbsp;#nbsp;#nbsp;"]
        direction TB
        F1["🔐 Login<br/>index.html"]:::fe
        F2["📊 Dashboard ·<br/>Invoices · Clients"]:::dash
        F3["🧮 Invoice builder<br/>live GST preview"]:::dash
        F4["🖨️ A4 tax invoice<br/>+ UPI QR"]:::fe
    end

    subgraph BE["#nbsp;#nbsp;#nbsp;⚙️ Backend#nbsp;#nbsp;#nbsp;"]
        direction TB
        B1["api.php<br/>JSON API + sessions"]:::be
        B2["GST engine<br/>CGST+SGST / IGST"]:::be
        B3["Validation<br/>GSTIN · IFSC · HSN"]:::be
    end

    subgraph DB["#nbsp;#nbsp;#nbsp;🗄️ Database#nbsp;#nbsp;#nbsp;"]
        direction TB
        D1[("clients ·<br/>products")]:::db
        D2[("invoices ·<br/>invoice_items")]:::db
        D3[("payments +<br/>invoice_view")]:::db
    end

    A1 --> F1
    A2 --> F4
    F1 --> F2
    F2 --> F3
    F2 --> F4
    F2 --> B1
    F3 --> B1
    B1 --> B2
    B1 --> B3
    B1 --> D1
    B2 --> D2
    B1 --> D3

    classDef user fill:#ffffff,stroke:#c084fc,stroke-width:2.2px,color:#581c87,rx:16,ry:16
    classDef fe fill:#ffffff,stroke:#60a5fa,stroke-width:2.2px,color:#1e3a8a,rx:16,ry:16
    classDef dash fill:#ffffff,stroke:#818cf8,stroke-width:2.2px,color:#312e81,rx:16,ry:16
    classDef be fill:#ffffff,stroke:#34d399,stroke-width:2.2px,color:#064e3b,rx:16,ry:16
    classDef db fill:#ffffff,stroke:#fbbf24,stroke-width:2.2px,color:#78350f
    style USERS fill:#f3e8ff,stroke:#e9d5ff,stroke-width:1px,rx:20,ry:20
    style FE fill:#dbeafe,stroke:#bfdbfe,stroke-width:1px,rx:20,ry:20
    style BE fill:#d1fae5,stroke:#a7f3d0,stroke-width:1px,rx:20,ry:20
    style DB fill:#fef3c7,stroke:#fde68a,stroke-width:1px,rx:20,ry:20
    linkStyle 0,1 stroke:#c084fc,stroke-width:2.2px
    linkStyle 2,3,4 stroke:#60a5fa,stroke-width:2.2px
    linkStyle 5,6,7,8 stroke:#34d399,stroke-width:2.2px
    linkStyle 9,10,11 stroke:#fbbf24,stroke-width:2.2px
```

## 🛠️ Technology used
| Layer | Technology | Where |
|---|---|---|
| Structure | **HTML5** | `index.html` (login), `app.html` (app), `invoice.html` (printable invoice) |
| Styling | **CSS3** (grid, flexbox, custom properties, `@media print` A4 layout, responsive) | `style.css` |
| Client logic | **JavaScript** (fetch API, Intl currency format, amount-in-words, GST preview, QR) | `app.js` |
| UI library | **React 18** (hooks, components, hash routing) via CDN | `components.jsx` |
| Backend | **PHP 8** (JSON API, sessions, validation, GST engine) | `api.php` |
| Database | **SQLite** via PDO, including a SQL **VIEW** for payment status | `db.php` → creates `invoiceflow.db` |

## 📁 Project structure
```
invoiceflow-gst/
├── index.html      Login page
├── app.html        Main app (React mounts here)
├── invoice.html    Printable A4 tax invoice
├── style.css       All styles (screen + print)
├── app.js          Helpers (₹ format, amount in words, GST maths) + login + invoice print
├── components.jsx  React screens: Dashboard, Invoices, Invoice detail, Builder, Clients, Products, Settings
├── api.php         JSON API
├── db.php          SQLite schema, GST calculation, demo data
├── start.bat       Double-click to run
└── README.md
```

## 🗄️ Database design (7 tables + 1 view)
- **users**: login accounts
- **business**: the seller's profile (GSTIN, state, bank, UPI, invoice prefix, next number, terms)
- **clients**: customers with GSTIN (optional for B2C) and state code
- **products**: item master with HSN/SAC, unit, price, GST rate
- **invoices**: header with all totals (taxable, CGST, SGST, IGST, round-off, total, paid)
- **invoice_items**: invoice lines (copy of description, HSN, rate so old invoices never change)
- **payments**: each payment received against an invoice
- **invoice_view** (VIEW): adds `balance`, `pay_status` and `days_overdue`, calculated live with SQL `CASE`

Relationships: `clients 1─N invoices 1─N invoice_items`, `invoices 1─N payments`, `products 1─N invoice_items`.

## 🧮 How GST is decided
```
seller state code (33 Tamil Nadu)  ==  client state code ?
        YES → intra-state → tax split equally: CGST (half) + SGST (half)
        NO  → inter-state → full tax as IGST
line taxable = qty × rate − discount
line tax     = line taxable × GST%
total        = round(taxable + tax) → difference shown as "Round off"
```

## 🚀 How to run
1. Double-click **`start.bat`**, or open a terminal in this folder and run:
   ```
   php -S localhost:8002
   ```
2. Open **http://localhost:8002** in your browser.
3. Login: **owner@invoiceflow.test** / **invoice123**

> An internet connection is needed for Google Fonts, React and the QR library (CDN).
> To reset all demo data, stop the server and delete `invoiceflow.db`.

## 🎬 Demo walkthrough
1. **Dashboard**: explain billed vs collected, ageing and GST collected.
2. **New invoice** for *Chennai Silks* (Tamil Nadu): the note says **CGST + SGST**. Switch the client to *Bengaluru Byte Labs* (Karnataka) and it changes to **IGST** instantly.
3. Add products, a discount and change quantities. Watch totals and the amount in words update live, then **Create invoice**.
4. **Print / PDF**: show the A4 tax invoice, HSN tax table and UPI QR (scan it with GPay or PhonePe to show the amount pre-filled).
5. **Record payment** of part of the amount and the status becomes *Partial*. Pay the rest and it becomes *Paid* with a PAID stamp on the print.
6. **Invoices → Overdue**: open one and show the payment reminder message.
7. **Clients → Add client**: type a GSTIN starting with `29` and the state auto-selects Karnataka. A mismatched GSTIN is rejected.

---

## 👩‍💻 Author

**Hemalatha M**
*I build AI that people rely on, and the systems that keep it honest.*

[GitHub](https://github.com/hemalatha-0307) · [LinkedIn](https://www.linkedin.com/in/hemalatha-m07)

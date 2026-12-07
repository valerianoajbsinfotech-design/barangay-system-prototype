# Tiger City Barangay Management System – UI Prototype

**Name(s):** Penduro, Faye Nichole; Mascareñas, Ace Peter Lolong; Valeriano, Allen James Villaraza; Monsod, Jasmine Sarmiento; Gaddi, Jun Carl Felizmena  
**Section:** BSIT 3-A

Clickable UI prototype based on the Figma design (Barangay Management System). All data is fictional. No backend, database or real login; actions are simulated.

## Folder structure
```
index.html        entry point (open this)
css/style.css     all styles
js/app.js         screens, sample data, simulated actions
docs/SCREENSHOT-GUIDE.md   ordered list of screenshots for the PDF
```

## How to open
1. Download or clone the repo.
2. Double-click `index.html` (any modern browser). No install or server needed.
3. Sign in with any values: **Sign in** = Resident, or click **Sign in as Admin** for the staff view.

## Main user flow (resident)
Login → Dashboard → Request & Transactions → select *Certificate of Residency* → fill form + upload ID → Submit → "Congratulations" dialog → Preview sample certificate → Request status → My Queue (new request appears).

## Requirement-to-screen checklist
| # | Requirement | Screen / section (sidebar or route) |
|---|---|---|
| 1 | Resident sign up + account created | `#signup`, `#created` |
| 2 | Resident / admin login | `#login`, `#login-admin` |
| 3 | Forgot password (find account, SMS/email code, reset, success) | `#forgot` → `#method` → `#code` → `#reset` → `#changed` |
| 4 | Resident dashboard (overview, announcement banner) | Dashboard `#dash` |
| 5 | Request Barangay Clearance (ID + Cedula upload) | Request & Transactions → `#form-clearance` |
| 6 | Request Certificate of Residency | `#form-residency` |
| 7 | Request Indigency Certificate | `#form-indigency` |
| 8 | Request Tax Exemption Certificate (SPA upload) | `#form-tax` |
| 9 | Request Business Permit (owners, e-signature) | `#form-business` |
| 10 | Request Barangay ID | `#form-id` |
| 11 | File upload simulation | Upload boxes on every form |
| 12 | Submission confirmation + document preview | "Congratulations" dialog, sample certificate |
| 13 | Request status / transaction history | `#status`, My transactions table |
| 14 | Queue number, position, estimated time | My Queue `#queue` |
| 15 | Search records (keyword, type, dates) | Search Records `#records` |
| 16 | Announcements, event details | Announcements `#news`, `#event` |
| 17 | FAQs | `#faq` |
| 18 | Contact / help center | `#contact`, sidebar help box |
| 19 | Admin dashboard (totals) | `#adash` |
| 20 | Admin request management, view details, approve/return | `#arequests` + dialog |
| 21 | Resident records by classification | Residences `#residents` |
| 22 | Reports (summary + table) | Reports `#reports` |
| 23 | Barangay officials directory | Officials `#officials` |
| 24 | Log out | Sidebar (bottom) |
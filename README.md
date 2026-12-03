# CA Notes Test Session — Enrollment Manager

A lightweight, single-file web application for managing student enrollments, fee collection, payment receipts, and onboarding workflows across **CAF** and **CFAP** test sessions.

**Live App:** https://uhsraof306-a11y.github.io/CA-Notes-Enrollment-/

---

## Key Features

- **Multi-Stage & Testing System Support:** Switch between **CAF** and **CFAP** stages and filter enrollments across **Regular**, **AI**, and **Nearpeer** testing systems.
- **Automatic Fee & Balance Calculation:** Dynamically calculates student fees based on the number of enrolled subjects (1, 2, or 3+ subjects), tracks received amounts and pending balances, and updates payment status (`Paid`, `Partial`, `Unpaid`).
- **Student Credential & Form Number Generator:** Automatically assigns sequential form numbers (e.g., `Test-CAF-Spring-27-0001`) and generates portal passwords from the student's CRN and name initials.
- **Onboarding Workflow Tracking:** 4-step checklist per student covering **WhatsApp group**, **Portal creation**, **Subject assignment**, and **Credential sharing**.
- **Multi-Receipt Attachments:** Attach multiple compressed image receipts (`PNG`, `JPG`) or `PDF` files per student with custom labels/installment notes.
- **Role-Based Admin Access (Up to 4 Admins):** Supports up to 4 authorized admins protected by individual PINs, while keeping all other visitors in **View-Only** mode. Includes an activity log tracking edits across admins.
- **Data Portability & Offline Resilience:** Auto-saves to browser `localStorage` (with optional Firebase Firestore cloud sync), and supports one-click **CSV export** and full **JSON backup / restore**.

---

## Quick Start & Usage

1. **Open the App:** Visit the live GitHub Pages URL above (or open `index.html` directly in any modern browser).
2. **Sign In as Admin:**
   - Click the **View Only · Admin Login** button in the top-right header.
   - Select **Admin 1 (Primary)** and enter the default PIN (`1234`).
   - Open **⚙ General settings** to update the default PIN, add up to 3 additional admins, or customize stage names, prefixes, and subject fee tiers.
3. **Add Enrollments:** Click **+ New admission**, fill in student details, select subjects, attach fee receipts, and save.
4. **Backup Regularly:** Use the **Backup** button to download a `.json` snapshot (including embedded receipts) or **Export CSV** for spreadsheet reporting.

---

## Tech Stack

- **Frontend:** Vanilla HTML5, CSS3, and JavaScript (zero build tools or external CSS frameworks required)
- **Storage & Sync:** Browser `localStorage` with optional Firebase Firestore (`v11.6.1`) real-time sync
- **Hosting:** GitHub Pages

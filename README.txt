HARTEK CNF MANAGEMENT PORTAL — RELEASE PACKAGE

ROOT FILES ONLY (no subdirectories)
- index.html — responsive web application
- manifest.json — mobile-installable PWA metadata
- sw.js — offline app-shell service worker
- README.txt — setup and deployment notes

SOURCE WORKBOOK REVIEWED
The attached CNF(2).xlsx contains:
1. CNF sheet: CNF number/date, CNF type, amendment, existing PO/vendor/project,
   existing budget, original and amended PO values, GST, savings vs budget,
   change nature (Quantity, Unit Rate, Delivery, Payment, Technical Specifications,
   Other), potential schedule impact, engineering/procurement/construction/critical
   path impact, and BDR requirement.
2. Calculation Sheet: Budget and UOM; PO (A) quantity/rate/amount; amended PO (B)
   quantity/rate/amount; amendment details (B-A) for quantity, rate and amount;
   item remarks; totals and GST.
3. Sheet2: CNF category values including New Item, Change In Unit Rate,
   Addition of New Items, PO Short Close, Scope Change, Final Amendment,
   Addition & Deletion of Items, Regularization and New order.

START
- Extract the ZIP. All files are in the same root folder.
- Open index.html in a modern browser.
- For mobile installation/offline app shell, host on HTTPS (or localhost).
  iPhone: open the HTTPS site in Safari > Share > Add to Home Screen.
  Android: open in Chrome > Install app / Add to Home screen.
- For GitHub Pages + Vercel, deploy the four root files without moving them into
  subfolders. Configure the hosting root to the folder containing index.html.

WORKFLOW CONFIGURED
- Initiator: Project Coordinator / Project Manager.
- Level 1: Project Manager.
- DGM Projects: conditional, when marked applicable.
- Services CNF: Construction Manager, then Construction Head.
- Engineering: conditional when engineering change/calculation is marked applicable.
- Project Head, then BU Head.
- CEO: included only when variation amount incl. GST exceeds INR 25,00,000
  AND CNF is marked Out of Budget = Yes.
- SCM: final approval / closure authority.
- Approve forwards to the next stage. Reject and Return require detailed remarks and
  return the CNF to the initiator. SCM closure requires closure remarks.
- Returned/rejected CNFs can be resubmitted.
- Separate active/generated and SCM-closed registers.
- Dashboard shows pending stage, pending approver, ageing and 48-hour threshold.
- Project names are selected from a dropdown; project master has a demo password gate.

CALCULATION MAPPING TO SOURCE WORKBOOK
- Budget total = sum of item Budget column.
- PO A = sum(PO Qty A × PO Rate A).
- PO B = sum(Amended Qty B × Amended Rate B).
- Amendment = PO B − PO A.
- GST on amendment = Amendment × GST percentage.
- Amendment incl. GST = Amendment + GST.
- Savings vs budget = Budget total − PO B.
- Savings % = Savings / Budget total × 100 (0% if budget is zero).
- BDR Required = Yes when Savings vs Budget is negative, matching workbook formula
  IF(G14<0,"Yes","No").
The supplied workbook uses 18% in its sample formulas; the app defaults to 18% but
allows the authorized preparer to enter the applicable rate.

IMPORTANT — PROTOTYPE / PRODUCTION
This package is a functional front-end prototype/PWA. Records are stored in the
current browser's localStorage and do not synchronize across users or devices.
The project password gate is a client-side demo gate, not secure authorization.
The email button opens a mail draft; it does not automatically send email.
The dashboard marks the 48-hour reminder threshold, but cannot send scheduled
background emails when the browser is closed. Approver actions in this build are
not authenticated against employee identities. Attachments are captured as notes,
not uploaded to centralized document storage.

For actual launch as a company-wide multi-user application, connect a backend and
database (e.g. PostgreSQL), implement SSO/role-based access, server-side project
master authorization, document storage, audit logging, and an email service
(Microsoft Graph / approved SMTP relay). Run a server-side scheduled job/queue to
send reminders at 48 hours to the current approver and optionally escalate.
Configure approver directory and site email addresses. Validate the finance team's
treatment of GST and whether the CEO threshold is evaluated inclusive or exclusive
of GST; this implementation applies the threshold to amendment amount including GST.

# ✅ Bridg.Money Admin Dashboard – Developer Checklist

**Version:** v1.0  
**Last Updated:** August 2025  
**Owner:** Bridg Financial Technologies Pvt. Ltd.

---

## 📦 0. Project Setup

- [ ] **UI Framework & Layout**: React + Tailwind (preferred), responsive layout
- [ ] **Auth Guard & Routing**: Admin login, RBAC middleware, protected routes
- [ ] **API Gateway Setup**: Route internal services (merchant, txn, kyc, etc.)
- [ ] **Error Logging**: Sentry or custom log service
- [ ] **Audit Logger**: Track admin actions on merchants, payouts, KYB, etc.

---

## 🧭 1. Core Layout & Navigation

- [ ] **Top Navigation Bar**: Global search, profile, notification bell, quick actions
- [ ] **Sidebar Menu**: Collapsible; icons + labels; role-based visibility
- [ ] **Right Quick View Panel**: Toggleable; recent failures, system health

---

## 📊 2. Dashboard Home (Landing Page)

- [ ] **KPI Cards**: Volume, merchants, KYC pending, float balance, etc.
- [ ] **Graphs**: Volume over time, payout success %, top merchants
- [ ] **Alerts Panel**: Failed txn, API errors, KYC rejects
- [ ] **Activity Feed**: Last 20 actions/events across platform

---

## 🧑‍💻 3. Merchant Management

- [ ] Merchant List Page (search, filters, pagination)
- [ ] View Merchant Details (KYC, usage, API keys)
- [ ] Add Merchant Modal (manual onboarding)
- [ ] Impersonate Feature (secure access, audit-logged)

---

## ✅ 4. KYC / KYB

- [ ] KYC Queue: Pending / Approved / Rejected
- [ ] Document Viewer + Download
- [ ] Manual Approve/Reject w/ comments
- [ ] Auto-verification (PAN, GST, email, bank)
- [ ] Re-upload Flow for rejected docs

---

## 💳 5. Payouts

- [ ] Transaction Table (filters, pagination)
- [ ] Bulk Actions (retry, cancel, export)
- [ ] Detail Drawer (metadata, logs, refund)
- [ ] Manual Payout Trigger

---

## 📥 6. Collections (VPA / VAM)

- [ ] Collection Table (status, UPI ref, date)
- [ ] VPA/VAM Ledger per merchant
- [ ] Reconciliation Input View

---

## 🔄 7. Reconciliation Engine

- [ ] Auto-Match Engine
- [ ] Manual Reconciliation Tool
- [ ] Upload Statement (CSV/SFTP)
- [ ] Recon Status Summary

---

## 🏦 8. Escrow Management

- [ ] Escrow Ledger (inflows/outflows/holds)
- [ ] Fund Release Request Queue
- [ ] Hold Configs
- [ ] Merchant-wise Escrow Settings

---

## 🔑 9. API & Key Management

- [ ] Generate / Revoke API Keys
- [ ] API Usage Logs
- [ ] Rate Limit Display
- [ ] IP Whitelisting

---

## 🧮 10. Billing & Pricing

- [ ] Assign Pricing Plans (flat or slab)
- [ ] Usage Tracking & Threshold Alerts
- [ ] Invoice Generator (PDF/email)
- [ ] Overages Reporting

---

## 💰 11. Float Management

- [ ] Float Dashboard (bank-wise)
- [ ] Float Threshold Alerts
- [ ] Float Usage Logs
- [ ] Link with Routing Engine

---

## 🧾 12. Document Vault

- [ ] Upload / View / Download Contracts
- [ ] Merchant-linked Storage
- [ ] Download Logs + History
- [ ] Version Control (optional)

---

## 🧪 13. Sandbox / Environment Controls

- [ ] Test / Live Toggle per Merchant
- [ ] API Monitoring in Sandbox
- [ ] Reset Test Data

---

## 🔄 14. Settlement Scheduler

- [ ] Merchant-wise T+1/T+2 Setup
- [ ] Skip Holidays Logic
- [ ] Settlement Logs + UTR Mapping
- [ ] Exportable Reports

---

## 🔀 15. Routing Engine (BridgRoute)

- [ ] Configure Bank Priority Rules
- [ ] Float/Failure-Based Logic
- [ ] Merchant-Specific Routing
- [ ] Routing History & Logs

---

## 🛡️ 16. Risk & Fraud Controls

- [ ] Payout Velocity Rules
- [ ] Amount Limits
- [ ] PAN / IP / Email Blacklists
- [ ] Trigger Auto-Escalations

---

## 🎫 17. Support & Ticketing

- [ ] View Tickets by Merchant
- [ ] Assign Agents & Priorities
- [ ] Internal Notes
- [ ] TAT & SLA Tracker

---

## 📈 18. Reports & Analytics

- [ ] Daily/Weekly Report Generator
- [ ] Merchant-wise Reports
- [ ] Scheduled Exports
- [ ] Custom Filters for Exports

---

## ⚙️ 19. System Settings & Admin

- [ ] Roles & RBAC (Superadmin, Ops, Compliance)
- [ ] Branding Configs (logo, theme, email)
- [ ] Notification Rules (email/SMS/webhook)
- [ ] Audit Logs of Admin Activity
- [ ] 2FA, Password Expiry, Session Security

---

## 🧠 Bonus Features (Optional)

- [ ] ML-based Fraud Detection
- [ ] Merchant Health Score
- [ ] AI-powered KYC Approval Risk
- [ ] Custom KPIs by Role (Ops, Risk, Admin)

---

## 📦 Deployment & Infra

- [ ] CI/CD Pipeline (GitHub Actions / Jenkins)
- [ ] Error Logging (Sentry / Cloudwatch)
- [ ] Service Logs (Txn, KYC, Admin)
- [ ] Version Control & Changelog

---

> 📌 For API contract, UI specs, and component wireframes — refer to `/docs` directory.

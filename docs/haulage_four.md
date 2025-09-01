# Haulage Fee Collection System – User Flows & Screen Inventory

> **Purpose**  
> Provide a clear, role‑by‑role breakdown of the critical user journeys (“userflows”) and the screens required to support them. This document is the baseline for wireframing and sprint slicing.

## Global Assumptions
- Web‑first, mobile‑responsive (PWA wrapper for Field Officers)
- **Authentication:** Manufacturers self‑register via a public **Sign‑Up** page, while Field Officers, Operational Managers, Admins, and Super Admins are invited through tokenised email links.
- **Daily Fee Model:** Each of the 10 vehicle categories carries a configurable daily fee. A vehicle must have a paid **day‑pass** for every calendar day it hauls goods; no fee is charged on idle days.
- **PWA Add‑to‑Home‑Screen Prompt:** Supported browsers will show a native install prompt; silently ignored where unsupported.
- **Security Event Logging:** Authentication failures, rate‑limit blocks, suspicious payloads, and blocked requests are streamed to a dedicated **Threat Log** collection for real‑time monitoring.
- All screens inherit a shared **Top Nav** (logo, role badge, notifications) and **Left Sidebar** (role‑scoped menu).
- Success criteria: each flow completes in ≤ 5 steps, latency < 300 ms for read ops on 3G.

---

## 1 Manufacturer
### Key User Stories
1. “Register my haulage vehicle, choose its type, and **see the exact daily fee up‑front.**”
2. “Pay the daily fee for one or many vehicles in a single click.”
3. “View and download my QR **day‑pass** any time.”
4. “Track most‑used vehicles and cumulative spend.”
5. “Chat with Admin/Ops to resolve issues quickly.”
6. “Update company profile or contact details.”

### Screen Inventory
1. **Sign‑Up Form**  
2. **Verify Email**  
3. **Manufacturer Dashboard**  
4. **Add Vehicle Form**  
5. **Daily Fee Selection & Checkout**  
6. **Payment Success**  
7. **Day‑Pass Modal**  
8. **Vehicle Detail**  
9. **Profile Settings**  
10. **Support Chat****  
2. **Verify Email**  
3. **Manufacturer Dashboard**  
4. **Add Vehicle Form**  
5. **Daily Fee Selection & Checkout**  
6. **Payment Success**  
7. **Day‑Pass Modal**  
8. **Vehicle Detail**  
9. **Profile Settings**

---
1. **Sign‑Up Form**  
2. **Verify Email**  
3. **Manufacturer Dashboard** (vehicle list shows type + fee)  
4. **Add Vehicle Form** (type dropdown with fee label)  
5. **Daily Fee Selection & Checkout** (auto‑fills fee per vehicle)  
6. **Payment Success**  
7. **Day‑Pass Modal**  
8. **Vehicle Detail**  
9. **Profile Settings**

---

## 2 Field Officer
### Key User Stories
1. “Quickly verify a vehicle’s payment status by **scanning a QR code**.”
2. “Manually enter a **short code** when the driver can’t show the QR.”
3. “Look up payment by **license plate** if no code is available.”
4. **“Chat with Ops Manager for clarifications.”**

### Core User Flows
1. “Quickly verify a vehicle’s payment status by **scanning a QR code**.”
2. “Manually enter a **short code** when the driver can’t show the QR.”
3. “Look up payment by **license plate** if no code is available.”

### Core User Flows
| Flow | Steps |
| --- | --- |
| **F1 | QR Scan (Default)** | 1. Login → **Field Officer Home** (camera auto‑opens) → 2. Scan QR → 3. **Verification Result Overlay** (green paid / red unpaid). |
| **F2 | Short‑Code Input** | 1. Home – tap **“Enter Code”** → 2. **Short‑Code Input** keypad → 3. Verify → 4. Result overlay. |
| **F3 | License‑Plate Lookup** | 1. Home – tap **“Plate Lookup”** → 2. Enter license number → 3. Date defaults today → 4. Verify → 5. Result overlay. |
| **F4 | Issue Penalty** | 1. From red result, tap “Issue Penalty” → 2. **Penalty Form** → 3. Submit → confirmation toast. |
| **F5 | Offline Queue Sync** | 1. Offline actions cached → 2. On reconnect, **Sync Banner** → 3. “Sync Now” uploads queue. |
| **F6 | Checkpoint Tagging (Silent)** | Every verification in F1‑F3 automatically includes the rostered `checkpointId`; backend stores event and deduplicates scans within 5‑minute window. |
| **F7 | Chat with Ops** | 1. Tap **Chat** icon → opens chat room bound to current checkpoint → 2. Send & receive messages (10‑sec polling). |

### Screen Inventory
1. Login  
2. Field Officer Home (QR Scanner + Short‑Code / Plate buttons)  
3. Short‑Code Input Screen  
4. Plate Lookup Screen  
5. Verification Result Overlay  
6. Penalty Form  
7. Penalty Confirmation  
8. Sync Banner & Queue View  
9. **Chat with Ops Manager**  
10. Settings (torch, language, logout)  
2. Field Officer Home (QR Scanner + Short‑Code / Plate buttons)  
3. Short‑Code Input Screen  
4. Plate Lookup Screen  
5. Verification Result Overlay  
6. Penalty Form  
7. Penalty Confirmation  
8. Sync Banner & Queue View  
9. Settings (torch, language, logout)

---
1. Login  
2. Field Officer Home (QR Scanner + buttons for Short Code / Plate Lookup)  
3. Short‑Code Input Screen  
4. Plate Lookup Screen  
5. Verification Result Overlay  
6. Penalty Form  
7. Penalty Confirmation  
8. Sync Banner & Queue View  
9. Settings (torch toggle, language, logout)

---
1. Admin Dashboard
2. **Vehicle Verification KPI** (unique vehicles per officer)  
3. **Chat Centre**  
4. User Management  
5. Invite Form  
6. Overrides Queue  
7. Override Review  
8. Audit Log  
9. **Export Centre**  
10. Notifications Centre  
11. Profile & Password
2. **Vehicle Verification KPI** (unique vehicles per officer)  
2. User Management  
3. Invite Form  
4. Overrides Queue  
5. Override Review  
6. Audit Log  
7. **Export Centre** (dataset selector, date‑range picker, generate buttons)  
8. Notifications Centre  
9. Profile & Password

---

## 3 Operational Manager
### Key User Stories
1. “Monitor daily transactions and penalties.”
2. **“Assign Field Officers to checkpoints each shift.”**
3. “Export reports for finance.”

### Core User Flows
| Flow | Steps |
| --- | --- |
| **O1 | Daily Dashboard Review** | 1. Login → **Ops Dashboard** (KPI tiles) → 2. Drill into **Transactions Table** → 3. Filter by status/date → 4. Click row → **Transaction Detail**. |
| **O2 | Override / Refund** | 1. Transaction Detail → “Request Override” → **Override Modal** → Submit → awaits Admin approval. |
| **O3 | Export CSV** | 1. Ops Dashboard → “Export” → choose date range → CSV download. |
| **O4 | Assign Checkpoints** | 1. **Checkpoint Assignment** screen → select date (defaults today) → multi‑select officers → choose **Checkpoint** dropdown → click **Assign** → success toast; roster stored. |
| **O5 | Chat Centre** | 1. Open **Chat Centre** → pick channel (Checkpoint / Manufacturer) → send & receive messages. |

### Screen Inventory
1. Ops Dashboard  
2. Transactions Table  
3. Transaction Detail  
4. Override Modal  
5. Export Dialog  
6. **Checkpoint Assignment**  
7. **Chat Centre**  
8. Notifications Centre  
9. Profile & Password  
2. Transactions Table  
3. Transaction Detail  
4. Override Modal  
5. Export Dialog  
6. **Checkpoint Assignment**  
7. Notifications Centre  
8. Profile & Password

---
## 5 Super Admin
### Key User Stories
1. Configure fee structure and global settings.
2. Backup/restore the database.
3. See system health & uptime.
4. **Generate/rotate API keys for Admins to access the Export API.**
5. **Monitor export usage logs to detect unusual data pulls.**
6. **Detect and triage malicious access attempts via the Threat Log.**

### Core User Flows
| Flow | Steps |
| --- | --- |
| **S1 | Adjust Fee Structure** | 1. **Global Settings** → “Fee Structure” → 2. **Fee Table** lists all 10 vehicle categories with editable `daily_fee` fields → 3. Inline validation, preview of revenue impact → 4. Save → 5. Changes propagate to new payments immediately (existing day‑passes stay locked). |
| **S2 | Trigger Backup** | 1. **Backup & DR** → “Run Backup Now” → 2. Progress bar → 3. Link to artifact. |
| **S3 | System Health** | 1. **Ops Center** (CPU, DB latency, error rate) → 2. Drill into **Service Detail** for alerts. |
| **S4 | API Key Management** | 1. **API Keys** page → 2. “Generate New Key” → 3. Copy once‑off token → 4. Assign to Admin → 5. Revoke or rotate keys as needed. |
| **S5 | View Export Usage Log** | 1. **Export Log** page → 2. Filter by dataset, actor, date → 3. Chart of row counts per day → 4. Export to CSV if required. |
| **S6 | Threat Log Review** | 1. **Threat Log** page shows real‑time table of events (timestamp, IP, reason) → 2. Click row → **Threat Detail Modal** with full request, geo‑lookup, prior history → 3. Actions: **Block IP**, **Mark False Positive**, **Download JSON**. |

### Screen Inventory
1. Global Settings  
2. Fee Structure Editor  
3. Ops Center  
4. Backup & DR  
5. Service Detail  
6. **API Key Management**  
7. **Export Usage Log**  
8. **Threat Log**  
9. **Chat Monitor (read‑only)**  
10. **Threat Detail Modal**  
11. User Access Matrix (read‑only view)  
2. Fee Structure Editor  
3. Ops Center  
4. Backup & DR  
5. Service Detail  
6. **API Key Management**  
7. **Export Usage Log**  
8. **Threat Log**  
9. **Threat Detail Modal**  
10. User Access Matrix (read‑only view)

---

## 6 Shared / Utility Screens Shared / Utility Screens
- Login / Password Reset / 2FA (if enabled)
- Invite Accept (all roles)
- 404 / 500 error states
- Terms of Service & Privacy

---

## Roadmap Linkage (updated)
- **Phase 1 (Weeks 1‑2)** → Login, Invite Accept, Dashboards stub.
- **Phase 2 (Weeks 3‑4)** → Manufacturer Vehicle Form, QR generation, Day‑Pass Modal, Field Officer Scanner, PWA prompt.
- **Phase 3 (Weeks 5‑6)** → Admin Export Centre, Super Admin API Key Management & Export Logs.
- **Phase 4+** → Remaining flows by role as per sprint plan.

---

> **Next Steps**  
> • Stakeholder review to confirm addition of Export API and monitoring screens.  
> • Update Figma wireframes to include Export Centre, API Key page, and System Monitoring widgets.  
> • Ensure audit event schema includes `EXPORT_REQUEST` events for usage log.


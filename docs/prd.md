TTha# Haulage Fee Collection Modernization Product Requirements Document (PRD)

**Version: 2.1**

## 1. Introduction

### 1.1. Goals and Background Context

-   Increase total monthly revenue collected from haulage fees by at least 30% within the first 6 months of statewide launch.
-   Reduce the average vehicle verification time by 90% and eliminate manual phone call verifications.
-   Achieve a 95% compliance rate among all active manufacturers and provide a fully auditable, real-time financial trail.
-   Achieve a high user satisfaction score (>4.5 stars) for manufacturers and reduce payment-related disputes by 75%.
-   Reduce time spent by internal staff on manual tasks and resolve all escalated issues within a 24-hour timeframe.

The State Government currently faces significant challenges in efficiently collecting daily haulage fees from manufacturers, leading to revenue leakage and operational inefficiencies. The existing manual process is slow, prone to fraud, and creates a high-friction experience for both manufacturers and government agency staff. This project aims to digitize and automate the entire fee collection lifecycle through a unified web application, providing a transparent, efficient, and fair system that maximizes revenue and improves user experience.

### 1.2. Problem Statement

-   Fraudulent or forged receipts in circulation
-   Manual verification delays causing bottlenecks
-   No centralized compliance history
-   No forecasting or analytics for management
-   Revenue leakages due to corruption and inefficiencies

### 1.3. Proposed Solution & Vision

A web + mobile PWA system enabling:
- Digital payments and assisted manual payments (with approval workflow)
- Vehicle/day-specific QR or Short Codes for verification
- Roadside verification via QR/Plate scan (with offline sync)
- Penalty issuance and override functions
- Dashboards, analytics, and revenue forecasting
- Immutable audit logs and security controls

The vision is to eliminate leakages, speed up verification, improve compliance, provide operational transparency, and enable data-driven revenue planning.

### 1.4. Change Log

| Date       | Version | Description                                       |
| :--------- | :------ | :------------------------------------------------ |
| 2025-08-31 | 2.1     | Added Developer Role & Super Admin Delegation.    |
| 2025-08-31 | 2.0     | Synthesized PRD from multiple sources.            |
| 2025-08-29 | 1.0     | Initial PRD Draft.                                |

## 2. Scope and Objectives

### 2.1. Primary Objectives

-   Achieve ≥95% revenue capture accuracy
-   Ensure compliance rate ≥90%
-   Provide real-time roadside verification (≤3s online, ≤6s offline)
-   Deliver forecasting accuracy with ≤10% variance

### 2.2. In-Scope Features

-   Authentication & Role Management
-   Manufacturer Registration & Fleet Management
-   Payment gateway integration & QR issuance
-   Manual payment entry with approval
-   Roadside verification (online/offline)
-   Penalty management with override
-   Dashboards & analytics (role-specific with date filtering)
-   Revenue forecasting
-   Audit logs & fraud prevention
-   Compliance Score for manufacturers
-   Abandoned cart tracking
-   Export Centre for data
-   API Key Management for secure data access
-   Threat Log for monitoring security events
-   Super Admin permission delegation
-   System Health Dashboard for Developer role

### 2.3. Out-of-Scope Features

-   Integration with external government tax systems
-   Full-scale mobile app store deployment (PWA only)
-   In-app chat functionality
-   Driver management as a separate user role
-   Collection of Tax Identification Number (TIN)

## 3. Stakeholders & User Roles

### 3.1. Stakeholders

-   Government Ministry/Agency: Provides oversight
-   Haulage Agent Client: Operates the platform

### 3.2. User Roles & Attributes

-   **Super Admin:**
    -   Super Admin ID (immutable), Emergency Contact Email/Phone, Two-Factor Auth Flag.
-   **Administrative Officer:**
    -   Employee ID, Department / Unit, Permission Level.
-   **Operations Manager:**
    -   Employee ID, Supervisory Region(s), Staff Supervised Count.
-   **Field Officer:**
    -   Employee ID, Assigned Zone/Region, Verification Device ID.
-   **Manufacturer (Public User):**
    -   Manufacturer ID, Company/Business Name, Business Registration Number (RC/BN), Contact Info, Address, Fleet Size, Status Flag (Active, Suspended, Blacklisted).
-   **Government Official (Invited):**
    -   Official ID, Ministry/Agency Affiliation, Role Type (Auditor, etc.), Read-Only Access Flag.
-   **Developer (Invited):**
    -   Developer ID, Contact Email, Read-Only access to system health data.

### 3.3. Role-Based Access Control (RBAC) Matrix

| Feature/Action                | Manufacturer | Field Officer | Ops Manager | Admin | Super Admin | Govt. Official | Developer |
| :---------------------------- | :----------: | :-----------: | :---------: | :---: | :---------: | :------------: | :-------: |
| **Accounts & Auth**           |              |               |             |       |             |                |           |
| Register Self                 |      ✅       |               |             |       |             |                |           |
| Invite Internal Users         |              |               |             |       |      ✅      |                |           |
| **Fleet & Payments**          |              |               |             |       |             |                |           |
| Manage Own Vehicles           |      ✅       |               |             |  ✅   |      ✅      |                |           |
| Make Online Payment           |      ✅       |               |             |  ✅   |      ✅      |                |           |
| Request Manual Payment        |      ✅       |               |             |  ✅   |      ✅      |                |           |
| Approve Manual Payment        |              |               |             |       |      ✅      |                |           |
| **Verification & Penalties**  |              |               |             |       |             |                |           |
| Verify Payment (QR/Plate)     |              |       ✅       |      ✅      |  ✅   |      ✅      |                |           |
| Issue Penalty                 |              |       ✅       |             |  ✅   |      ✅      |                |           |
| Request Penalty Override      |      ✅       |               |      ✅      |  ✅   |             |                |           |
| Approve Penalty Override      |              |               |             |       |      ✅      |                |           |
| **Dashboards & Data**         |              |               |             |       |             |                |           |
| View Own Dashboard            |      ✅       |       ✅       |      ✅      |  ✅   |      ✅      |       ✅       |           |
| View System-wide Dashboards   |              |               |      ✅      |  ✅   |      ✅      |                |           |
| Export Data (from own dash)   |              |               |             |       |             |       ✅       |           |
| Access Read-Only Data API     |              |               |             |       |             |       ✅       |           |
| **System & Security**         |              |               |             |       |             |                |           |
| Adjust Fee Structure          |              |               |             |       |      ✅      |                |           |
| Delegate Permissions          |              |               |             |       |      ✅      |                |           |
| View Audit/Threat Logs        |              |               |             |  ✅   |      ✅      |                |           |
| View System Health Dashboard  |              |               |             |       |             |                |     ✅     |

## 4. Functional Requirements (Epics & User Stories)

*(Note: All dashboards must support filtering by pre-defined ranges (Today, This Week, etc.) and a custom date range.)*

### **Epic 1: Foundation & Core Platform**
*Expanded Goal: To establish the fundamental technical infrastructure and user management capabilities, enabling secure access to the application and providing a basic public-facing presence.*

#### **Story 1.1: Project Setup & Core PWA**
- **User Story:** As a developer, I want to set up the project repository, core PWA structure, and deployment pipelines, so that we have a foundational, deployable application.
- **Acceptance Criteria:**
  1. Project repository is initialized.
  2. Basic PWA structure is in place (manifest, service worker).
  3. CI/CD pipelines are configured for frontend and backend.

#### **Story 1.2: User Registration (Manufacturer)**
- **User Story:** As a new Manufacturer, I want to register my company, so that I can create an account and access the portal.
- **Screen Inventory:** Sign-Up Form, Verify Email Page.
- **Acceptance Criteria:**
  1. Public registration page is accessible.
  2. Users can register with company details and a password.
  3. Email verification is required to activate the account.

#### **Story 1.3: User Login & Role-Based Access**
- **User Story:** As a registered user, I want to securely log in, so that I can access my role-specific dashboard.
- **Screen Inventory:** Login Page.
- **Acceptance Criteria:**
  1. Users can log in with registered credentials.
  2. JWT tokens are issued upon successful login.
  3. Unauthorized access to role-specific routes is prevented.

### **Epic 2: Manufacturer Self-Service & Payment**
*Expanded Goal: To empower manufacturers to independently manage their vehicle fleet and efficiently pay daily haulage fees through a user-friendly self-service portal.*

#### **Story 2.1: Manufacturer Dashboard**
- **User Story:** As a Manufacturer, I want to see a dashboard with an overview of my fleet, KPIs, and payment history, so that I can easily manage my operations.
- **Screen Inventory:** Manufacturer Dashboard.
- **Acceptance Criteria:**
  1. Dashboard displays a list of registered vehicles.
  2. Dashboard shows KPIs: total fees paid, active vehicles, compliance score, available credits.
  3. Dashboard provides clear navigation to add vehicles and make payments.

#### **Story 2.2: Vehicle Management**
- **User Story:** As a Manufacturer, I want to add, edit, and remove vehicles from my fleet, so that my records are accurate.
- **Screen Inventory:** Add/Edit Vehicle Form.
- **Acceptance Criteria:**
  1. Provides a form to add a new vehicle with required details.
  2. Allows editing and removing of existing vehicles.

#### **Story 2.3: Daily Fee Payment (Shopping Cart)**
- **User Story:** As a Manufacturer, I want to select one or more vehicles and pay their daily haulage fees in a single transaction, so that I can efficiently manage payments.
- **Screen Inventory:** Daily Fee Selection & Checkout, Payment Success Page.
- **Acceptance Criteria:**
  1. Allows selection of multiple vehicles for payment.
  2. Accurately calculates the total fee.
  3. Integrates with payment gateways.
  4. Tracks abandoned carts for administrative follow-up.

### **Epic 3: Field Operations & Verification**
*Expanded Goal: To equip Field Officers with a robust and efficient tool for real-time verification of haulage fee payments on the road.*

#### **Story 3.1: Field Officer Dashboard & Verification**
- **User Story:** As a Field Officer, I want to quickly verify a vehicle’s payment status by scanning a QR code or entering a license plate, so that I can perform my duties efficiently.
- **Screen Inventory:** Field Officer Home (QR Scanner), Short-Code/Plate Lookup Screen, Verification Result Overlay.
- **Acceptance Criteria:**
  1. PWA provides a functional QR code scanner and manual input for license plates.
  2. Performs a real-time lookup of the payment status.
  3. Clearly displays the payment status as "Valid", "Invalid", or "Valid (Underpayment Pending)".

### **Epic 4: Internal Operations & Management**
*Expanded Goal: To provide Operations Managers and Administrative Officers with the essential tools to manage field activities, support manufacturers, and oversee daily operations.*

#### **Story 4.1: Operations Manager Dashboard**
- **User Story:** As an Operations Manager, I want a dashboard to oversee field activities and Field Officer performance, so that I can effectively manage my team.
- **Screen Inventory:** Ops Dashboard, Transactions Table, Checkpoint Assignment.
- **Acceptance Criteria:**
  1. Dashboard displays a summary of active Field Officers and their assignments.
  2. Provides tools for scheduling officers to checkpoints.

#### **Story 4.2: Administrative Officer Dashboard**
- **User Story:** As an Administrative Officer, I want a dashboard to manage manufacturer accounts and assisted payments, so that I can provide support.
- **Screen Inventory:** Admin Dashboard, User Management, Overrides Queue.
- **Acceptance Criteria:**
  1. Provides an interface to search for and manage manufacturer profiles.
  2. Allows for processing assisted payments, which triggers a Super Admin approval workflow.

### **Epic 5: Financial Controls & Compliance**
*Expanded Goal: To implement robust financial mechanisms for managing payment discrepancies, enforcing compliance, and tracking manufacturer behavior.*

#### **Story 5.1: Payment Correction Workflow**
- **User Story:** As an Operations Manager, I want to handle payment discrepancies, so that financial accuracy is maintained.
- **Screen Inventory:** Override Modal, Transaction Detail Page.
- **Acceptance Criteria:**
  1. System automatically detects underpayments and notifies relevant parties.
  2. Provides an interface for the Ops Manager to issue a payment link for an underpayment.
  3. Provides an interface for the Ops Manager to issue an account credit for an overpayment.

#### **Story 5.2: Compliance Score**
- **User Story:** As the system, I want to calculate and display a compliance score for each manufacturer, so that their payment behavior can be tracked and incentivized.
- **Acceptance Criteria:**
  1. A compliance score is calculated based on payment history, underpayments, and penalties.
  2. The score is visible on the Manufacturer and Operations Manager dashboards.

### **Epic 6: Global Oversight & Transparency**
*Expanded Goal: To provide the Super Administrator and Government Officials with comprehensive control and visibility over the entire system.*

#### **Story 6.1: Super Admin Global Dashboard**
- **User Story:** As a Super Administrator, I want a global dashboard with key system health, security, and financial overview metrics, so that I can monitor the entire operation.
- **Screen Inventory:** Global Settings, Fee Structure Editor, API Key Management, Threat Log, Export Usage Log.
- **Acceptance Criteria:**
  1. Dashboard displays threat logs and security health indicators.
  2. Provides tools to manage system configuration like fees and penalties.
  3. Allows for management of API keys for external data access.

#### **Story 6.2: Super Admin Permission Delegation**
- **User Story:** As a Super Administrator, I want to be able to temporarily delegate a subset of my permissions to another internal user, so that they can provide cover or handle specific tasks.
- **Acceptance Criteria:**
  1. Provides an interface to select a user and the specific permissions to delegate.
  2. Requires a set duration for the delegation.
  3. All actions taken by the delegate are logged with a special flag in the audit trail.

#### **Story 6.3: Government Official Portal**
- **User Story:** As a Government Official, I want to access a secure, read-only portal displaying key project metrics, so that I can monitor the system’s performance.
- **Screen Inventory:** Government Official Dashboard.
- **Acceptance Criteria:**
  1. Access is granted via an invite from the Super Admin.
  2. Dashboard displays high-level, aggregated KPIs (e.g., Total Revenue, Compliance Rate).
  3. Allows for exporting the aggregated dashboard data.

### **Epic 7: System Observability & Monitoring**
*Expanded Goal: To provide the development team with the necessary tools to monitor system health and diagnose issues post-handover.*

#### **Story 7.1: Developer System Health Dashboard**
- **User Story:** As a Developer, I want to access a dashboard with real-time technical metrics, so that I can monitor system health and diagnose issues without accessing sensitive data.
- **Screen Inventory:** System Health Dashboard.
- **Acceptance Criteria:**
  1. Access is granted via an invite from the Super Admin to the "Developer" role.
  2. Dashboard displays technical metrics only (e.g., API latency, error rates, DB performance).
  3. The dashboard contains no personally identifiable information or business-sensitive financial data.

#### **Story 7.2: Automated Alerting**
- **User Story:** As the system, I want to automatically send alerts to a designated developer contact when critical technical thresholds are breached, so that issues can be addressed proactively.
- **Acceptance Criteria:**
  1. Alerts are triggered for events like high error rates, slow response times, or server resource exhaustion.
  2. Alerts are sent via a configurable channel (e.g., email).

## 5. Non-Functional Requirements

-   **Performance:** Roadside verification ≤3s online / ≤6s offline; dashboards ≤300ms p95.
-   **Availability:** Uptime ≥99.5%; RPO ≤24h, RTO ≤4h.
-   **Security:** Full RBAC, 2FA for SA/Admin/Ops, all data encrypted at rest and in transit, comprehensive audit and threat logs, API key rotation and quotas.
-   **Usability:** Simple UI for low-digital-literacy users, offline-first PWA for Field Officers.
-   **Scalability:** System designed to handle 10x baseline load.

## 6. Technical Specifications

-   **Technology Stack:**
    -   **Frontend:** Vanilla JavaScript, HTML, CSS (Responsive Web Design)
    -   **Backend:** Node.js with Express.js
    -   **Database:** MongoDB
-   **Architecture:**
    -   A single Progressive Web App (PWA) will serve all user roles.
    -   The application will follow a microservices-oriented architecture.

## 7. Roadmap & Milestones

This project will be delivered as a single, full-scope release. The milestones are as follows:
1.  PRD Sign-off
2.  UI/UX Wireframes and Final Designs
3.  Development Sprints (covering all epics)
4.  Comprehensive Testing and UAT
5.  Production Deployment
6.  Training & Handover

## 8. Constraints, Assumptions, and Dependencies

-   **Constraints:** Limited internet connectivity in some areas.
-   **Assumptions:** Stakeholder cooperation and availability of basic vehicle/hauler data from the Client.
-   **Dependencies:** Payment gateway reliability, government approvals, and hosting infrastructure setup.

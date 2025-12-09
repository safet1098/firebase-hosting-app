# calmshare-dev
Secure document sharing portal for allied health
# CalmShare Portal (Development Repository)

CalmShare is a secure, multi-tenant document-sharing web application designed for allied health professionals.  
This repository contains the front-end codebase and development assets for the CalmShare MVP refactor.

The goal is to transition an existing internal client portal (used by Real Calm Psychology) into a scalable,
secure, commercially-ready SaaS product capable of serving multiple independent organisations with strict
privacy boundaries.

---

## 🔹 Project Background

I (Anita) currently operate **Real Calm Connected (RCC)** — a private client portal used only within my 
psychology practice. RCC enables clients to view and share documents securely.

### Why RCC appears in this repo
- RCC was the **starting point** for CalmShare’s functionality.
- Some code patterns (e.g., tab structures, booking UI remnants, document-upload logic) originated from RCC.
- RCC **cannot** be shared directly for privacy reasons, but its **rules** are provided in `/docs` purely as 
  architectural reference.

RCC is a **separate Firebase project** that stores **real client data**, and the developer does **not** have access to it.

CalmShare is a **new product** with:
- its own Firebase dev project (`calmshare-dev`),
- its own architecture,
- its own security requirements,
- and a multi-tenant design suitable for commercial use.

---

## 🔹 Current State of the Codebase

The code here:
- originates from the RCC portal,
- contains **UI components** and **functions** that reference bookings, appointments, and other 
  psychology-specific elements,
- but these are **not required** for CalmShare and will be removed or refactored by the developer.

The developer should treat this as:
> “A partially built front-end that demonstrates how the current portal works,
> but needs to be refactored, modularised, secured, and generalised for multi-tenant commercial use.”

---

## 🔹 Repository Structure


---

## 🔹 Firebase Projects

### Development Project  
All development work occurs in:  
**`calmshare-dev`**  
This project contains **no real data** and uses temporary baseline security rules.  
The developer can deploy freely here.

### RCC Project (Reference Only)  
RCC is the original portal used in my practice.  
It:
- contains real client data,
- is not accessible to developers,
- provides architectural reference only (rules in `/docs`).

### CalmShare Production Project  
(Not created yet.)  
This will house CalmShare’s live multi-tenant environment after development is complete.

---

## 🔹 Developer Responsibilities (Summary)

- Implement **multi-tenant architecture** (`organisations/{orgId}/...`)
- Create robust **Firestore & Storage security rules** enforcing:
  - org isolation  
  - admin vs client roles  
  - prevention of privilege escalation  
- Introduce **custom claims** (`orgId`, `role`)
- Modularise the codebase:
  - `auth.js`
  - `db.js`
  - `storage.js`
  - `ui.js`
  - `config.js`
- Remove/disable booking-related or RCC-specific logic
- Implement **per-organisation branding**
- Prepare the portal for **SaaS/white-label distribution**

---

## 🔹 Getting Started (for Developers)

1. Clone this repository.
2. Use **calmshare-dev** Firebase config (provided separately).
3. Test Firestore/Storage rules using Firebase Emulator Suite.
4. Use branches + Pull Requests for all work.
5. All deployments should go to **calmshare-dev**, not RCC or any future production project.

---

If anything in the structure needs clarification, feel free to reach out.


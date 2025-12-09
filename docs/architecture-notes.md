# CalmShare – Architecture Notes

These notes describe the intended high-level architecture for the CalmShare platform.  
They provide context for the developer before completing the formal Milestone 1 architecture deliverables.

CalmShare is a secure, multi-tenant document-sharing web application intended for allied health providers.
It is based on the internal Real Calm Connected (RCC) portal but must be redesigned for commercial use,
organisational isolation, and role-based access control.

---

## 🔹 1. Multi-Tenant Structure (High-Level)

CalmShare must support multiple **independent organisations** ("tenants"), each with their own:

- admin users  
- client users  
- documents  
- branding  
- settings  

Data from one organisation must be completely invisible to all others.

### Recommended top-level Firestore structure:
organisations/{orgId}
├── users/{uid}
├── documents/{docId}
├── uploads/{uploadId}
└── settings/{settingsId}

### Notes:
- `orgId` is the primary scoping key for all reads/writes.
- All queries in the UI must include `orgId`.
- Users receive `orgId` via **Firebase Auth custom claims**.
- Booking logic from RCC is not required and will be removed.

---

## 🔹 2. Roles and Permissions

CalmShare uses two primary roles:

- **Admin**  
  - Can see all documents within their organisation  
  - Can manage settings  
  - Can upload/download/delete any files  
  - Can invite/manage users  
  - Assigned manually or via Cloud Function

- **Client**  
  - Can only view or upload documents that they own  
  - Cannot access other clients' files  
  - Cannot change organisation settings  

### User identity must be enforced by:
- `request.auth.uid`
- `request.auth.token.role`
- `request.auth.token.orgId`

---

## 🔹 3. Firebase Auth Custom Claims

When a user is created or added to an organisation, a Cloud Function sets:

```json
{
  "orgId": "abc123",
  "role": "admin" | "client"
}

Behaviour

Claims are the source of truth for permissions.

Claims are refreshed using getIdTokenResult(true) on login.

The frontend should never trust Firestore fields like user.role or user.orgId.

Firestore rules must always check:

request.auth.token.orgId

request.auth.token.role

request.auth.uid

Only backend code (Cloud Functions) can assign or modify roles or orgId.

Admins are the only users who can invite or configure users for their organisation.

## 🔹 4. Firestore Security – High-Level Intent

Security rules must enforce:

✔ Organisation Isolation

Users can read/write only documents whose orgId matches their own claim.

No cross-organisation access in any query, read, list, or write operation.

All collection access must require an explicit orgId check.

✔ Role-Based Access

Admin:

Full access to all documents within their organisation.

Can manage organisation settings.

Can upload/download/delete any files within the org.

Client:

Can only access documents where ownerUid == request.auth.uid.

Cannot access organisation settings.

Cannot view other clients' documents.

✔ Prevention of Privilege Escalation

Rules must block changes to protected fields such as:

orgId

role

ownerUid

any system-level fields that determine access

Rules must validate that:

request.resource.data.orgId == resource.data.orgId

request.resource.data.role == resource.data.role (unless admin explicitly updating)

Clients cannot create or assign themselves admin roles.

## 🔹 5. Storage Architecture

Recommended folder structure:

/orgs/{orgId}/users/{uid}/files/{fileId}


Storage rules must ensure:

✔ Organisation Isolation

request.auth.token.orgId must match the folder-level {orgId}

No listing or reading outside the user’s organisation

✔ Role-Based Access

Admins may read/write across all user folders within their own organisation.

Clients may only read/write inside their personal user folder:

/orgs/{orgId}/users/{request.auth.uid}/files/{fileId}

✔ Safe Write Validation

Rules must verify:

The uploaded file path’s orgId matches the claim.

Clients cannot upload files into other users' folders.

Writes cannot override metadata belonging to another organisation.

## 🔹 6. Code Modularisation Plan

To support maintainability and multi-tenant design, the codebase should migrate to:

public/
  ├── auth.js         (login, logout, token refresh, claim processing)
  ├── db.js           (all Firestore queries + listeners)
  ├── storage.js      (upload, download, delete logic)
  ├── ui.js           (DOM manipulation, reusable components)
  ├── config.js       (branding, org settings, environment)
  └── index.html

Benefits

Cleaner separation of concerns

Easier to maintain and scale

Supports a SaaS/white-label model

Makes security boundaries clearer

Supports future extension into React or another framework if needed

## 🔹 7. Organisation Branding Layer

Each organisation should be able to customise:

name

logo

accent colour

contact email

optional welcome message

Stored under:

organisations/{orgId}/settings

Behaviour

Branding loads immediately after login, based on the user’s orgId claim.

Branding data updates UI elements dynamically (logo, colours, headings).

No hard-coded organisation names or colours in the core code.

## 🔹 8. Removal of RCC-Specific Logic

CalmShare must not include:

booking or appointment functionality

Splose API integrations

psychology-specific data flows

RCC-specific UI elements or assumptions

Notes

Booking-related UI/code may still exist in the current codebase.

This code should be safely removed or refactored during development.

The purpose of preserving it initially is to give context on existing patterns.

## 🔹 9. Development Workflow

All work must occur in the calmshare-dev Firebase project.

Developers should use branches + pull requests.

Rules and architecture must be tested using the Firebase Emulator Suite.

No deployments will be made to a CalmShare production project until the architecture is approved.

RCC remains completely separate and is not accessed or modified.

## 🔹 10. Goals for Milestone 1

The deliverables for the first milestone:

Multi-tenant Firestore structure

Draft Firestore rules (org isolation, roles, safe writes)

Draft Storage rules

Custom claims strategy + Cloud Function approach

Code modularisation plan

SaaS-ready folder structure

Short implementation roadmap for Milestone 2

These architecture notes provide background and intent for those deliverables.

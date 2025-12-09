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


# Secure Multi-Tenant Document Sharing Portal — Milestone 1

Prepared for: Anita Hamersley  
Prepared by: Safet Zeciri  
Date: December 9, 2025

## Architecture & Security Design Package

### Overview
This document defines the architecture and security model for converting the existing internal portal into a scalable, multi-tenant document-sharing system suitable for multiple clinics and allied health organisations.

Design goals:
- Organisation-level data separation
- Strong security controls
- Clear admin vs client role boundaries
- Simple configuration for branding
- A structure that can grow into a SaaS or white-label product

Note: No changes have been made to the live Firebase project yet. This is a planning and design milestone.

---

## 1. Multi-Tenant Architecture

### 1.1 Core Idea
Each clinic/organisation is an isolated tenant. All users and documents are linked to exactly one `orgId`. The `orgId` flows through:
- Firebase Auth custom claims
- Firestore document paths
- Storage file paths
- UI routing and filtering

This ensures one organisation cannot access another organisation’s data — a health-privacy requirement.

### 1.2 Firestore Structure
```
organisations/{orgId}
  settings/
    branding            # logo, clinicName, clinicEmail, themeColor
  users/{userId}
  documents/{docId}
  uploads/{uploadId}
```

Collections explained:
- `organisations/`: Top-level tenants. Each clinic gets one `orgId`.
- `organisations/{orgId}/users/`: Users belonging to that organisation (admins, practitioners, clients).
- `organisations/{orgId}/documents/`: Documents uploaded, shared, or generated for clients.
  - Fields (example):
    - `ownerId`: UID of the client
    - `uploadedBy`: UID of admin/practitioner
    - `createdAt`
    - `filePath`
- `organisations/{orgId}/settings/branding`: Branding config for white-label/SaaS use:
  - `logoUrl`
  - `clinicName`
  - `clinicEmail`
  - `themeColor`

This allows custom UI per organisation without changing code.

---

## 2. Authentication & Custom Claims

### 2.1 Custom Claims Structure
Each user receives a claim when created or updated:

```json
{
  "orgId": "clinic123",
  "role": "admin" | "client" | "practitioner"
}
```

Roles:
- Admin → Full access within their organisation
- Practitioner → Similar to admin but restricted from certain admin-only configuration
- Client → Can only access their own documents

Claims are set via a Cloud Function:

```js
admin.auth().setCustomUserClaims(uid, {
  orgId: orgId,
  role: role
});
```

### 2.2 Frontend Usage
The frontend reads claims after login:

```js
const token = await currentUser.getIdTokenResult(true);
const role = token.claims.role;
const orgId = token.claims.orgId;
```

These values control:
- Firestore query scopes
- Storage paths
- Navigation (admin dashboard vs client view)

---

## 3. Firestore Security Rules Design

### 3.1 Core Principles
1. User must be authenticated
2. User must belong to the same organisation as the document
3. User role determines what actions they can take
4. Users cannot modify restricted fields like `role` or `orgId`

### 3.2 Rule Pattern (Readable Explanation)
- Admins: Can read/write any document inside their organisation
- Practitioners: Same org-wide access but only within allowed operations (customisable)
- Clients: Can only read/write documents where `ownerId == uid` and cannot access other clients’ or admin data

### 3.3 Example Rule Structure
```rules
match /organisations/{orgId}/documents/{docId} {
  allow read, write: if request.auth != null
                     && request.auth.token.orgId == orgId
                     && isAllowed(docId);

  function isAllowed(docId) {
    let role = request.auth.token.role;

    // admins and practitioners can access all
    if (role == 'admin' || role == 'practitioner') return true;

    // clients can only access their own documents
    return resource.data.ownerId == request.auth.uid;
  }
}
```

Privilege escalation prevention:
- Users are not allowed to write fields like `role`, `orgId`, `uploadedBy`
- Rules enforce:
  - `!("role" in request.resource.data)`
  - `!("orgId" in request.resource.data)`

---

## 4. Firebase Storage Architecture

### 4.1 Folder Structure
Each organisation has its own folder:

```
/orgs/{orgId}/users/{uid}/files/{fileId}
```

This mirrors Firestore structure and guarantees isolation.

### 4.2 Storage Rules
Readable version:
- User must be logged in
- Their claim `orgId` must match the folder path
- Admins/practitioners can access any file in their org
- Clients can only access files where `ownerId == uid`

Example rules:
```rules
match /orgs/{orgId}/users/{userId}/files/{fileId} {
  allow read, write: if request.auth != null
                     && request.auth.token.orgId == orgId
                     && (
                          request.auth.token.role in ['admin','practitioner']
                          || request.auth.uid == userId
                        );
}
```

---

## 5. Branding & Configuration System

Each organisation has a simple config document at:

```
organisations/{orgId}/settings/branding
```

Fields:
- `logoUrl`
- `clinicName`
- `clinicEmail`
- `themeColor`

Frontend loads this at login, allowing:
- Different logos
- Different clinic names
- Different email footers
- Optional colour scheme

This enables white-label or SaaS distribution with no code duplication.

---

## 6. Tenant Onboarding Model

When a new clinic joins:
1. Create a new `orgId` document
2. Insert a `settings/branding` doc with default or provided branding
3. Create admin user and assign: `orgId = newOrgId`, `role = 'admin'`
4. Admin logs in and invites practitioners and clients
5. All data lives inside that `orgId` namespace

This onboarding is simple and scalable.

---

## 7. How This Architecture Protects Privacy

In plain language:
- Every user is locked into exactly one organisation
- All data access checks include `orgId`
- A client can never read another client’s documents
- Admins cannot accidentally access data from another clinic
- Storage folders mirror the Firestore structure
- Role escalation is prevented at the rule level
- Branding is isolated and secure

This design aligns with strong privacy practices suitable for allied-health use.

---

## 8. Next Steps (Milestones 2 and 3 Preview)

### Milestone 2 — Refactor Codebase
- Modularise JS
- Remove unused features
- Centralise Firestore + Storage logic
- Improve error handling
- Implement branding loader

### Milestone 3 — Apply Architecture in Firebase
- Update rules
- Set custom claims
- Add tenant onboarding functions
- Deploy safely
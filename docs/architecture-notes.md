# CalmShare – Architecture Notes

These notes describe the intended high-level architecture for the CalmShare platform.

CalmShare is a secure, multi-tenant document-sharing web application intended for allied health providers. It is based on the internal Real Calm Connected (RCC) portal but must be redesigned for commercial use, organisational isolation, and role-based access control.

## 1. Multi-tenant structure (high level)

CalmShare must support multiple independent organisations ("tenants"), each with their own:

- admin users
- client users
- documents
- branding
- settings

Data from one organisation must be completely invisible to all others.

**Recommended top-level Firestore structure (example):**

```
organisations/{orgId}
    users/{uid}
    documents/{docId}
    uploads/{uploadId}
    settings/{settingsId}
```

**Notes:**

- orgId is the primary scoping key for all reads and writes.
- All queries in the UI should include orgId.
- Users receive orgId via Firebase Auth custom claims.
- Booking logic from RCC is not required and will be removed.

## 2. Roles and permissions

There are two main roles:

### Admin

- Can see all documents within their organisation.
- Can upload, download and delete any files in the organisation.
- Can manage organisation settings.
- Can invite and configure users.
- Assigned manually or via Cloud Function.

### Client

- Can only view or upload documents that they own.
- Cannot access other clients' files.
- Cannot change organisation settings.

User identity must be enforced by:

- `request.auth.uid`
- `request.auth.token.role`
- `request.auth.token.orgId`

## 3. Firebase Auth custom claims

When a user is created or added to an organisation, a Cloud Function sets claims similar to:

```json
{
  "orgId": "abc123",
  "role": "admin"
}
```

or:

```json
{
  "orgId": "abc123",
  "role": "client"
}
```

**Behaviour:**

- Claims are the source of truth for permissions.
- Claims are refreshed using `getIdTokenResult(true)` on login.
- The frontend should never rely on Firestore fields like `user.role` or `user.orgId`.
- Firestore rules must always validate:
  - `request.auth.token.orgId`
  - `request.auth.token.role`
  - `request.auth.uid`
- Only backend Cloud Functions can assign or modify `orgId` and `role`.
- Admins are the only users allowed to invite or configure other users for their organisation.

## 4. Firestore security – high level intent

Security rules must enforce:

### Organisation isolation

- Users can read and write only documents whose `orgId` matches their own claim.
- No cross-organisation access is allowed in any query, read, list or write operation.
- All collection access must include an explicit `orgId` check.

### Role-based access

**Admin:**

- Full access to all documents within their organisation.
- Can manage organisation settings.
- Can upload, download and delete any files in the organisation.

**Client:**

- Can only access documents where `ownerUid == request.auth.uid`.
- Cannot access organisation settings.
- Cannot view other clients' documents.

### Prevention of privilege escalation

Rules must block changes to protected fields such as:

- `orgId`
- `role`
- `ownerUid`
- any other system-level fields that determine access

Rules should ensure, for example:

- `request.resource.data.orgId == resource.data.orgId`
- `request.resource.data.role == resource.data.role` (except when explicitly updated by an admin)
- Clients must not be able to create or assign themselves admin roles.

## 5. Storage architecture

**Recommended folder structure:**

```
/orgs/{orgId}/users/{uid}/files/{fileId}
```

Storage rules must ensure:

### Organisation isolation

- `request.auth.token.orgId` must match the folder-level `{orgId}`.
- Users cannot list or read outside their organisation.

### Role-based access

- Admins may read and write across all user folders within their own organisation.
- Clients may only read and write inside their own user folder:
  ```
  /orgs/{orgId}/users/{request.auth.uid}/files/{fileId}
  ```

### Safe write validation

Rules must verify:

- The uploaded file path's `orgId` matches the user's claim.
- Clients cannot upload files into other users' folders.
- Writes cannot override metadata belonging to another organisation.

## 6. Code modularisation plan

The existing RCC code is monolithic (HTML and JS tightly coupled). CalmShare should be split into modules, for example:

```
public/
  auth.js        // login, logout, token refresh, claim handling
  db.js          // all Firestore queries and listeners
  storage.js     // upload, download, delete logic
  ui.js          // DOM manipulation and reusable components
  config.js      // branding, org settings, environment config
  index.html
```

**Benefits:**

- Clear separation of concerns.
- Easier to maintain and scale.
- Supports a SaaS / white-label model.
- Makes security boundaries clearer.
- Easier for future developers to onboard.

## 7. Organisation branding layer

Each organisation should be able to customise:

- name
- logo
- accent colour
- contact email
- optional welcome message

**Suggested storage:**

```
organisations/{orgId}/settings
```

**Behaviour:**

- Branding loads after login, based on the user's `orgId` claim.
- Branding data updates UI elements dynamically (logo, colours, headings).
- Core code should not hard-code organisation names or colours.

## 8. Removal of RCC-specific logic

CalmShare must not include:

- booking or appointment functionality
- Splose API integrations
- psychology-specific data flows
- RCC-specific UI elements or assumptions

**Notes:**

- Booking-related UI and code may still exist in the initial codebase.
- This code should be safely removed or refactored during development.
- The purpose of preserving it initially is to give the developer context on existing patterns.

## 9. Development workflow

- All work is done in the calmshare-dev Firebase project.
- The developer should use branches and pull requests for changes.
- Firestore and Storage rules should be tested using the Firebase Emulator Suite where possible.
- No deployments are made to a CalmShare production project until the architecture and rules are approved.
- RCC remains completely separate and is not accessed or modified as part of CalmShare development.

## 10. Goals for Milestone 1

Milestone 1 should deliver:

- A proposed multi-tenant Firestore structure.
- Draft Firestore security rules:
  - organisation isolation
  - admin vs client permissions
  - safe update of protected fields
- Draft Firebase Storage rules using the org / user / files folder structure.
- A documented custom claims strategy and Cloud Function approach.
- A proposed code modularisation structure (auth, db, storage, ui, config).
- A short implementation roadmap for the main build (Milestone 2).

These notes provide background and intent for those deliverables.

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



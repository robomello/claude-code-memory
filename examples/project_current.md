---
name: auth-rewrite-project
description: Ongoing auth middleware rewrite driven by compliance requirements
type: project
---

Auth middleware is being rewritten to replace session token storage mechanism.

**Why:** Legal/compliance flagged the old approach for storing session tokens in a way that doesn't meet new data residency requirements. This is not a tech-debt cleanup.
**How to apply:** Scope decisions should favor compliance over developer ergonomics. Don't suggest shortcuts that bypass the new token storage pattern.

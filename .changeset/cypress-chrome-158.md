---
'www': patch
'auth': patch
---

Upgrade Cypress to 15.21.2. Chrome 158 and later made `cypress run` stop with `* is not a valid URL` when it opened a second spec, which failed the smoke tests on every PR and hid most of the full E2E run on `main`.

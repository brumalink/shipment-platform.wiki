# Release process

1. Changes are merged to `main` through reviewed pull requests.
2. When a release is ready, the backend lead creates a tag `vX.Y.Z` – the CHANGELOG section is generated from the
   merged changes.
3. A GitHub release is published with the API specification and, for GDP-relevant changes, a PDF of the affected
   documents attached (used as evidence in validation records).
4. Deployment: `staging` → customer UAT (if needed) → `prod`, approved by DevOps and, for GDP-relevant changes, QA.
5. QA updates the validation record in `gdp-compliance-docs` when required.

| Change type | QA approval | Validation record |
|---|---|---|
| Excursion rules, custody chain | required | update required |
| New endpoint, non-GDP | not required | no |
| Security fix | informed | no (unless GDP-relevant) |

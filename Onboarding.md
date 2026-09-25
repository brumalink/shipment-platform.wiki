# Onboarding – your first week

## Day 1

- [ ] Get access: code hosting organization, chat, staging environment (ask Aleksandra)
- [ ] Read the architecture overview (`docs/architecture.md`)
- [ ] Read the ADRs in `docs/adr/`
- [ ] **GDP induction training** with QA (2 hours, mandatory before you touch GDP-relevant documents)

## Day 2–3

- [ ] Walk through the API specification with Jakub
- [ ] Shadow a dispatcher in the WAW control room for 2 hours
- [ ] Read SOP-TR-07 in `gdp-compliance-docs` – you need to understand what an excursion means for the business

## Day 4–5

- [ ] Pick a `good first issue`
- [ ] Open your first pull request – use the template, fill in the GDP impact section

## Things that surprise new people

- Changes to `docs/excursion-rules.md` or the custody chain need **QA approval** (see CODEOWNERS). This is not
  bureaucracy – the auditor will ask who approved each change.
- We never rewrite history on `main` or delete release branches. The repository is part of our GDP evidence and is
  backed up daily; restores are tested every quarter.

# Tasks

## 1. Evidence options menu

- [x] 1.1 Add `iso` (ECO:0000266, "sequence orthology evidence used in manual assertion", `GO_REF:0000024`) and `ic` (ECO:0000305, "curator inference used in manual assertion", `GO_REF:0000036`) to `EVIDENCE_AUTO_POPULATE` in `src/features/annotations/data/annotationConfig.ts`, and update its comment. Verify with `npm run type-check`.
- [x] 1.2 In `AnnotationForm.tsx`, label the menu items "ISS", "ISO", "IC" and "Clear Values", as in the Visual Pathway Editor. ISS/ISO/IC fill through `fillEvidence`, which sets the evidence and reference and empties With/From; "Clear Values" empties the row's evidence code, reference and with/from. Update the ISS unit and e2e tests to the new label. Verify that `npm run type-check`, `npm run lint`, `npm run knip` and `npm run test` pass.
- [x] 1.3 Manual check with `npm run dev`, logged in on a model: in the create form, type `UniProtKB:P12345` in With/From, open the evidence row's ⋮ ("Evidence options") and check it lists ISS, ISO, IC, Clear Values. Choose "ISO": expect Evidence "sequence orthology evidence used in manual assertion", Reference `GO_REF:0000024`, With/From empty. Choose "IC": expect "curator inference used in manual assertion" and `GO_REF:0000036`. Choose "Clear Values": expect Evidence, Reference and With/From empty, with the gene product, relation and GO term unchanged.

## Workflow follow-up

- Open the PR referencing #101 and leave the issue open for the curators.
- Archive the change after merge.

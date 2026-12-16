# Tasks

## 1. Cleanup on save

- [x] 1.1 In `services/databaseIdentifiers.ts`, add `stripInvisible` (removes `/\p{Cf}/gu`) and call it first in `formatWithFrom` and `formatReference`; make `formatReference` remove all whitespace from the reference (design decisions 1–3). Verify that `npm run type-check` passes and the existing `databaseIdentifiers`, `annotationOperations` and `annotationFormRules` tests pass.
- [x] 1.2 Call `stripInvisible` on the input of `validateWithFrom` and of `parseReferences` in `services/referenceList.ts` (design decision 4). Verify that `npm run lint`, `npm run knip` and `npm run test` pass.
- [x] 1.3 Re-run the earlier probe (a throwaway Vitest file, deleted afterwards) over U+FEFF, U+200B, U+200C, U+200D, U+2060, U+00AD, U+00A0 and U+202F, at the end and inside a with/from and a reference, plus one inside a database prefix. Verify that every stored value is clean and every one passes validation.
- [x] 1.4 Manual check with `npm run dev`, logged in on a model. In the browser console run `copy('PomBase:SPAC3G9.09c​')`, paste it into the create form's With/From, and save an annotation with reference `PMID:12345`. Expect no form error and, in the table, With `PomBase:SPAC3G9.09c`. Then on that row click Edit reference, paste the result of `copy('PMID:12345﻿')` and save: expect no warning and Reference `PMID:12345`. Expect Minerva's saved `with` and `source` values to have no invisible characters (check the batch in the Network tab).

## Workflow follow-up

- Open the PR referencing #109 and geneontology/noctua-visual-pathway-editor#306; leave the issues open for the curators.
- Archive the change after merge.

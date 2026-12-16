# Design

## Context

Every reference and with/from SAE writes goes through two helpers in `services/databaseIdentifiers.ts`:

- `splitReferences` (with `formatReference`) for `source` values: used by `addFact` (create, Add More Gene(s), Add More Reference(s), Edit relation's evidence copy) and `buildEditEvidenceAnnotationOperations` (Edit reference).
- `formatWithFrom` for the `with` value: the same two builders (create and copies, Edit with/from).

The checks before saving are `isValidReferenceList` (built on `splitReferences`) and `validateWithFrom`, used by the create form's rules and the inline editors. Add More Reference(s) parses pasted text with `parseReferences` in `services/referenceList.ts`.

Today `formatWithFrom` removes all `\s`, which in JavaScript includes U+FEFF and U+00A0 but not the zero-width characters (U+200B–U+200D), U+2060 or U+00AD. `formatReference` only trims each half of `DB:accession`.

## Goals / Non-Goals

**Goals:**
- One cleanup, applied where values are formatted for Minerva, so every save path gets it.

**Non-Goals:**
- Cleaning while typing or on blur; rewriting values already in a model.

## Decisions

**1. Remove Unicode format characters (`\p{Cf}`).**
A `stripInvisible` helper in `databaseIdentifiers.ts` replaces `/\p{Cf}/gu` with nothing. The format category holds U+FEFF, U+200B–U+200F, U+202A–U+202E, U+2060–U+2064, U+00AD and similar: characters with no visible glyph that never belong in an identifier. It leaves out ordinary letters, digits and punctuation, so no valid accession changes.
*Alternative:* a hand-made list of code points. Rejected: it would miss the next one pasted in.

**2. Clean in the formatting helpers.**
`formatWithFrom` and `formatReference` call `stripInvisible` first. Because every builder already goes through them, create, the inline editors, Add More Reference(s) and copied evidence are all covered with no change to the builders or components.

**3. A reference is stored without whitespace.**
`formatReference` removes all whitespace from each reference (it already splits several on `|` first), the same as `formatWithFrom` does for with/from. A `DB:accession` reference never contains whitespace, and this also drops a non-breaking space inside one.

**4. Checks read the cleaned value.**
`isValidReferenceList` already formats through `splitReferences`. `validateWithFrom` and `parseReferences` call `stripInvisible` on their input first, so an ID that differs only by an invisible character (even inside its database prefix) is not reported as invalid, and the error messages never quote an invisible character.

## Risks / Trade-offs

- [An inline editor compares the new value with the old to skip an unchanged save; a stored value with an invisible character won't compare equal to its cleaned form] → The save goes through and replaces the stored value with the clean one, which is the point.
- [Removing whitespace inside a reference could change a value that is not `DB:accession`] → The editors and the form already reject anything that isn't `DB:accession`.

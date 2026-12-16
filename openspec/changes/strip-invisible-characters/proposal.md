# Proposal

## Why

Invisible characters pasted into an evidence ID end up in the model and break GAF export with GORULE:0000027 "Bad id syntax" for IDs that look correct (geneontology/noctua-visual-pathway-editor#306, geneontology/GOEx-pipeline#2). SAE already drops U+FEFF at the end of an ID, but zero-width spaces, joiners, word joiners and soft hyphens are saved as typed in both Reference and With/From, and U+FEFF or a non-breaking space inside a reference is kept too (#109).

## What Changes

- On save, every reference and with/from SAE writes has its invisible format characters removed (U+FEFF, U+200B–U+200F, U+2060–U+2064, U+00AD and the rest of Unicode's format characters).
- A reference is stored with no whitespace inside it, as with/from already is (`DB:accession` never contains a space).
- This covers every path that writes them: the create form, the table's Edit reference and Edit with/from, Add More Reference(s), and evidence copied by Edit relation and Add More Gene(s).
- The checks that run before saving (the create form's errors, the inline editors' warnings, Add More Reference(s)' invalid list) read the cleaned value, so an ID that only differs by an invisible character is not reported as invalid.
- Nothing changes in the fields while the curator types; the cleanup happens on save.

## Out of scope

- Cleaning values already stored in existing models. They are cleaned only when that evidence is saved again through SAE.
- Free-text fields: comments, model title.
- The Visual Pathway Editor's own handling of geneontology/noctua-visual-pathway-editor#306.

## Capabilities

### New Capabilities

_None._

### Modified Capabilities

- `annotation-creation`: references and with/from of a new annotation are stored without invisible characters, and a reference without whitespace.
- `annotation-editing`: the same for Edit reference, Edit with/from and Add More Reference(s).

## Impact

- `src/features/annotations/services/databaseIdentifiers.ts`: the shared reference and with/from formatting and validation.
- `src/features/annotations/services/referenceList.ts`: Add More Reference(s)' PMID parsing.
- Minerva receives the cleaned `source` and `with` values; nothing else in the batches changes.

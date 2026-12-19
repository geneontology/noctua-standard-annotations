# Spec Delta

## ADDED Requirements

### Requirement: Edited references and with/from drop invisible characters
Saving the "Reference" or "With/From" editor, and every evidence that Edit relation or Add More
Gene(s) copies, SHALL store each reference and with/from without invisible format characters
(such as U+FEFF, U+200B–U+200F, U+2060–U+2064 and U+00AD) and each reference without
whitespace. The editors' warnings SHALL read the value with those characters removed.

#### Scenario: Editing a reference pasted with a zero-width space
- **WHEN** the curator saves the Reference editor with `PMID:12345` followed by U+200B
- **THEN** each evidence individual of the row ends with the `source` value `PMID:12345`
- **AND** no warning shows

#### Scenario: Editing a with/from pasted with a word joiner
- **WHEN** the curator saves the With/From editor with `MGI:` + U+2060 + `104683`
- **THEN** each evidence individual's new `with` value is `MGI:104683`

### Requirement: Add More Reference(s) ignores invisible characters
Add More Reference(s) SHALL read pasted PMIDs with invisible format characters removed, so a
PMID that differs only by such a character is accepted rather than listed as invalid.

#### Scenario: A pasted PMID with a byte order mark
- **WHEN** the curator pastes `12345` followed by U+FEFF
- **THEN** `PMID:12345` is offered and nothing is listed as invalid

# Spec Delta

## ADDED Requirements

### Requirement: Invisible characters are dropped on save
On Save, every reference and with/from SHALL be stored without invisible format characters
(such as U+FEFF, U+200B–U+200F, U+2060–U+2064 and U+00AD), wherever they appear in the value,
and each reference SHALL be stored without whitespace. The form's checks SHALL read the value
with those characters removed.

#### Scenario: Zero-width space after a with/from accession
- **WHEN** the curator saves with/from `PomBase:SPAC3G9.09c` followed by U+200B
- **THEN** the `with` value is `PomBase:SPAC3G9.09c`

#### Scenario: Byte order mark inside a reference
- **WHEN** the curator saves the reference `PMID:123` + U+FEFF + `45`
- **THEN** the `source` value is `PMID:12345`

#### Scenario: Non-breaking space inside a reference
- **WHEN** the curator saves the reference `GO_REF:00000` + U+00A0 + `24`
- **THEN** the `source` value is `GO_REF:0000024`

#### Scenario: Invisible character in a database prefix
- **WHEN** the with/from is `Pom` + U+200B + `Base:SPAC3G9.09c`
- **THEN** the form shows no with/from error
- **AND** the saved `with` value is `PomBase:SPAC3G9.09c`

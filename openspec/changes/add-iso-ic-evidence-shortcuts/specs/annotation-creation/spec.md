# Spec Delta

## MODIFIED Requirements

### Requirement: Evidence fields
The form SHALL have one evidence row with an "Evidence" field that searches ECO evidence terms
(offering the model's evidence codes before anything is typed), a "Reference" field and a
"With/From" field, and an "Evidence options" menu offering, in order, "ISS", "ISO", "IC" and
"Clear Values". ISS, ISO and IC SHALL set the evidence and the reference and empty With/From.

#### Scenario: Add ISS Evidence
- **WHEN** the curator chooses "ISS"
- **THEN** the evidence is "sequence similarity evidence used in manual assertion" (ECO:0000250)
- **AND** the reference is `GO_REF:0000024`

#### Scenario: ISO
- **WHEN** the curator chooses "ISO"
- **THEN** the evidence is "sequence orthology evidence used in manual assertion" (ECO:0000266)
- **AND** the reference is `GO_REF:0000024`

#### Scenario: IC
- **WHEN** the curator chooses "IC"
- **THEN** the evidence is "curator inference used in manual assertion" (ECO:0000305)
- **AND** the reference is `GO_REF:0000036`

#### Scenario: With/From is emptied
- **WHEN** the curator has typed `UniProtKB:P12345` in With/From and chooses "ISO"
- **THEN** With/From is empty

#### Scenario: Clear Values
- **WHEN** the curator chooses "Clear Values" on a row with an evidence, a reference and a with/from
- **THEN** the row's Evidence, Reference and With/From are empty
- **AND** the rest of the form is unchanged

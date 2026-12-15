# Proposal

## Why

The create form's "Evidence options" menu only fills ISS. Curators who annotate by orthology (ISO) or curator inference (IC) have to type the evidence code and look up the GO_REF by hand each time. The Visual Pathway Editor's evidence menu already offers ISS, ISO and IC, and a way to clear the row (#101).

## What Changes

The create form's "Evidence options" menu matches the Visual Pathway Editor's evidence menu (geneontology/noctua-visual-pathway-editor#254, geneontology/noctua-visual-pathway-editor#215):

- **"ISS"** (renamed from "Add ISS Evidence"): "sequence similarity evidence used in manual assertion" (ECO:0000250) and `GO_REF:0000024`.
- **"ISO"** (new): "sequence orthology evidence used in manual assertion" (ECO:0000266) and `GO_REF:0000024`.
- **"IC"** (new): "curator inference used in manual assertion" (ECO:0000305) and `GO_REF:0000036`.
- **"Clear Values"** (new): empties the row's Evidence, Reference and With/From.
- ISS, ISO and IC empty With/From, as in the Visual Pathway Editor. Until now "Add ISS Evidence" left With/From as it was.

## Out of scope

- The inline evidence editors in the annotations table (Edit evidence / reference / with/from on a saved row).
- Showing the items only for some aspects or relations: the menu shows all of them on every row, as it shows ISS today.
- The form-level "Clear" button, which already resets the whole form.

## Capabilities

### New Capabilities

_None._

### Modified Capabilities

- `annotation-creation`: the "Evidence fields" requirement's "Evidence options" menu becomes "ISS", "ISO", "IC" and "Clear Values", and the quick-fills empty With/From.

## Impact

- `src/features/annotations/data/annotationConfig.ts`: ISO and IC added to the pre-filled evidence table beside ND and ISS.
- `src/features/annotations/components/AnnotationForm.tsx`: the evidence row's menu items, and the quick-fill emptying With/From.
- The ISS unit and e2e tests use the new label.
- No change to what Minerva receives: the form saves whatever the row holds, as before.

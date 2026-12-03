# Method access

This repository reports what was found when one public guardrail judge's cited
evidence was checked against what the judge was given. Under The Consilience's
protect-first policy (3 December 2026), the method and code that produced these
findings are withheld from the public repository. They are available to
reviewers and collaborators on request.

## What is withheld

- the grounding package (`consilience_judges/`: the extractor, the normaliser,
  the grounding check and the guardrail adapter);
- the study driver and the renderer (`study/`);
- the technical reference (`docs/TECHNICAL_REFERENCE.md`);
- the tests and the packaging and continuous-integration files.

## What stays public here

- the findings and the rendered results table (`README.md`,
  `docs/tables/glider_multilingual.md`), with the counts, the preregistered
  predictions and what held or failed;
- the preregistration (`prereg/glider_multilingual_prereg.md`);
- the machine-readable results and the per-item receipts
  (`results/*.json`, `results/*_receipts.jsonl`), which hold metric counts,
  file hashes, and per-phrase hashes with a location only. No text from the
  study's rows, the judge's inputs or the judge's explanations is copied here.

The published findings name the public study that was checked and carry the
counts with the limits stated.

## Commitment hash

The removed bundle for this pass is committed to:

```
sha256 = d71f24b56e57449ad368c85309aa364ff8af7d579d453f29be4e06469fdc5453
```

The hash is SHA-256 over the sorted `path␠␠sha256(file)` list of the removed
files (two spaces between path and hash), the same form used across the other
Consilience repositories. The per-file list is held privately in
`consilience-docs/docs/ip-protection/REMOVED_MANIFEST.md`. Anyone holding the
originals can recompute it and confirm exactly what was withheld.

## Contact

Anuja Khatri, anuja@theconsilience.io

Method details are available to reviewers and collaborators on request.

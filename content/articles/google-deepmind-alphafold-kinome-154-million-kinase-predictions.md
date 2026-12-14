title: Google DeepMind Releases AlphaFold Kinome, Adding 154.7 Million Kinase Predictions to the AlphaFold Database
dek: The model ranks which kinases are likely to phosphorylate serine and threonine sites across six species, and is free for non-commercial research.
date: 2026-12-10
category: AI
company: Google
source: Google DeepMind|https://deepmind.google/blog/alphafold-kinome-mapping-the-internal-wiring-of-the-cell/
---
Google DeepMind and EMBL-EBI have added AlphaFold Kinome to the AlphaFold Protein Structure Database, giving researchers predictions of which kinase enzymes act on which protein sites. DeepMind published the announcement on December 10, and EMBL posted its own notice the same day.

## What was released

Kinases attach phosphate groups to proteins, a process central to cell signaling. DeepMind says the responsible kinase is unknown for more than 95% of identified phosphorylation sites across species.

- **Scale:** About 154.7 million kinase-site pairs covering 548,045 phosphosites and 1,303 catalytic kinases, according to Unite.AI's summary of the release.
- **Species:** Human, mouse, fruit fly, nematode worm, budding yeast and fission yeast.
- **Scope:** Serine and threonine sites only. Tyrosine kinases were not evaluated or released.
- **Access:** Free for non-commercial and academic use; EMBL lists the data under a CC-BY-NC license.
- **Method:** The model adapts AlphaFold 3 to work with full-length kinase and substrate sequences plus magnesium and ADP cofactors.

## Performance and validation

DeepMind reports its own benchmarks. On held-out human sites evaluated against 372 active serine/threonine kinases, the true kinase had a median rank of 12, compared with 33 for experimentally derived peptide-based profiles, per Unite.AI. Roughly 80% of catalogued human sites fall in the four highest trust tiers.

To test predictions experimentally, researchers in Sir Paul Nurse's lab at the Francis Crick Institute switched off the cell-division kinase Ark1 in fission yeast. Predicted targets rapidly lost their phosphate tags, including on proteins not previously linked to Ark1.

## Limits

The predictions estimate biochemical compatibility and do not show that an interaction occurs in a living cell, which also depends on factors such as expression and timing. Performance is weaker for highly divergent kinases. Unite.AI reports the underlying manuscript is under peer review.

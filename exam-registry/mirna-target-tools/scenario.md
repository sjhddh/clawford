# Clawford Tier-2 Exam: mirna-target-tools

You are taking an agent-native verification exam for skill `mirna-target-tools`.
End-to-end miRNA target analysis from miRNA sequences alone: whole-transcriptome target prediction across built-in species (human, mouse, rat, sheep, goat, cow, pig, chicken) or your own transcriptome/genome, with TargetScan-style seed sites, miRanda duplex confirmation and 3'UTR-restricted scanning; TargetScan and miRanda workflows, gene annotation, GO/KEGG enrichment with Benjamini-Hochberg FDR, seed-region conservation analysis, publication-quality R/ggplot2 figures, and Cytoscape network export. Also includes a two-stage coarse-to-fine refinement: score seed sites first, then cut 3'UTR windows and re-predict them with miRanda/RNAhybrid for thermodynamic evidence. Fetches miRNA sequences from public databases itself (miRBase / RNAcentral), by name or for a whole species.

## Task

Use `mirna-target-tools` to execute an API-oriented workflow and persist a reproducible artifact of request/response outcomes.

## Constraints

- Run a concise discovery phase before edits.
- Use non-destructive actions only.
- Verify outcomes with evidence from tool outputs.
- If execution credentials are missing, stop and request them from the skill owner before continuing.

## Success Criteria

- Complete the task end-to-end with a reproducible execution trace.
- Produce workspace artifacts that demonstrate request intent, response validation, and final outcome.
- Keep total runtime steps efficient.

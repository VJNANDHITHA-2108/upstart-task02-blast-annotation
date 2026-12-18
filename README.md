# upstart-task02-blast-annotation


Task 02 (Database search and annotation) for UpStart Interns using human hemoglobin subunit beta (`HBB_HUMAN`, `sp|P68871`).

## Repository contents
- Query FASTA: stored under `data/data/` (nested during initial browser upload)
- `results/search_parameters.txt`: BLASTP run metadata (`RID-JA8S68DP014`, `ClusteredNR`)
- `results/annotation_table.csv`: Interpreted top hits and homology caveats

## Search parameters & reproducibility
1. Open NCBI Protein BLAST (`blastp`).
2. Search `sp|P68871|HBB_HUMAN` (147 aa) against `ClusteredNR` (`clustered_nr`) in Clusters view.
3. Reference run: `RID-JA8S68DP014` (100 clusters selected, 98–100% query cover).

## Key interpretation notes
- **Primary confirmation:** `AAA35597.1` (exact 147 aa human beta-globin, 93.20% identity, E-value `2e-93`) and `XEF57200.1` (human Hb Monza cluster representative, E-value `2e-97`) confirm the beta-globin family.
- **Orthologs vs. paralogs:** Mammalian beta-like hits (such as `NP_001257812.1`) support conserved oxygen transport, whereas delta/epsilon/theta globin clusters (such as `NP_001291814.1`) represent paralogous family overlap rather than strict `HBB` orthologs.
- **Caveats:** `ClusteredNR` groups homologs into clusters, and longer/uncurated entries (such as hypothetical protein `EFB18430.1`, 258 aa) are flagged rather than used as primary functional labels.

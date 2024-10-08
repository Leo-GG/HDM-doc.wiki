# Proteomics

We do untargeted proteomics on blood plasma samples. Peptides mass and charge are determined by MS and then identified as putative protein(s).

Protein digestion (trypsin) -> MS (mass+charge) -> Possible peptide ID from DB -> Fragment each peptide -> assign ID

- Minimum peptide size is 7, to avoid ambiguity when identifying proteins
- Minimum charge is 2+, for the same reason. 2+ should cover ionized ends of peptide (NH3+ ---K+)
- Output is a matrix of N samples times M peptides.
- When peptides are assigned to protein groups there is limited overlap (there is not a lot of ambiguity, but might happen)
- Normalization is done with Prostar, we receive LOESS normalized, log2-transformed data
- Protein groups annotated with "\_CONT" are considered contaminants. This is **relevant for cell culture**. (I guess there is no known list of contaminants for plasma samples).

# Prospectivo

Equipment tests begin in October, data expected in November. First run expected in January.

# Piloto

All samples were run with older equipment; data may or may not be compatible (considering equipment and protocol changes PLUS batch effect). Longitudinal data is available on the server.

# Retrospectivo

No proteomics planned on retrospective samples.

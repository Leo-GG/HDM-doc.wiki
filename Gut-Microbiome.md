# Gut microbiome

We use shotgun metagenomics to get data from the patients' gut microbiome. The technique samples and sequences the DNA present on stool samples. Then the reads are aligned to the human reference genome to identify reads from the "host" and remove them. The remaining reads are aligned to microbes references to identify the different organisms present. 

Stool samples are processed by the BCCRU and sequenced at the genomics facility at CNIO.

I process this data using [Kraken2](https://ccb.jhu.edu/software/kraken2/) through the [Sunbeam pipeline](https://sunbeam.readthedocs.io/en/stable/). This outputs a taxonomy and a number of counts per identified taxon. Then I use [Bracken](https://ccb.jhu.edu/software/bracken/) to estimate the actual abundances (the taxonomy from Kraken2 should NOT be used to analyze abundances).

It is possible to do functional/pathway analysis by mapping reads to proteins/functions. I tested [HumanN](https://github.com/biobakery/humann) for this, but did not run it on all the data.

- I used hg38 reference for the host
- I used the PlusPF database for Kraken2
- The pipeline was ran on CNIO's cluster, Sunbeam scripts and config files are there
- I ran Sunbeam with default parameters (e.g. k-mer lenght=35, minimizer length=31...)

I uploaded the output of Bracken as **counts** (number of reads assigned to a given taxon) and **abundances** (relative abundance of reads of a given taxa in the ensemble of a sample).

## Technical notes

- The output of Kraken2 and Bracken is a taxonomy and a matrix of counts per taxon detected. Using Bracken, this can be set to any taxonomic level (species, genera, family...). 
- When comparing samples, I treat the count matrix as compositional data, so I use the Centered-Log Ratio transformation (see https://www.mdpi.com/2225-1154/3/1/135 for example).


# Prospectivo

# Piloto

# Retrospectivo


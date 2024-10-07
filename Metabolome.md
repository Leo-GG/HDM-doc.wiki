# Metabolome

We have data from blood and stool samples metabolome, determined by MS. The samples are processed at CNIO and the analysis is performed by [General Metabolics](https://generalmetabolics.com/).
This is an untargeted analysis, with a variable number of metabolites found per batch.

The data is NOT normalized. The company suggested that I apply quantile normalization, if I want to normalize. 
There is NO imputation.

There is a QC process during sample processing which applies drift correction if needed (both raw and corrected data are provided).

## Comments on artifacts
(from General Metabolics)
- Don't trust palmitate readings (??)
- Mass spec creates a REDOX environment, pay attention to reduced sulfur species (NADH?)
- Add a blank sample with the extraction solution only
- Correlations between different ions might be caused by the fractioning process (e.g. if a Phosphate group detaches from something else, both will have similar intensities)
- Don't trust exotic secondary metabolites

## Batch effect

It is likely that we find a batch effect in this data. To prevent it, samples from the prospective study are run together with a pooled sample from the first batch, which can be used as an internal control. 

To quantify the strength of the batch effect (w/o correction) we ran *some* of the pilot samples on the first batch of the prospective study. 

Comparing the results:
- We have 10 common pilot samples (done in both batches)
- There are 596 from over 1000 labeled ions which are common to both
- Mean intensities are on average 1.72 times higher on the first batch
- There are plenty (~120) of metabolites with high intensities (in the range of the samples) in the 'buffer_extraction' sample

# Prospectivo

# Piloto

# Retrospectivo

 
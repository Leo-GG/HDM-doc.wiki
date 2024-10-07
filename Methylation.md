# Methylation

Whole blood DNA methylation data obtained from [Infinium EPICv2 chips](https://emea.illumina.com/science/technology/microarray/infinium-methylation-assay.html). 

Support files: https://emea.support.illumina.com/downloads/infinium-methylationepic-v2-0-product-files.html

Webinars from Illumina
https://emea.support.illumina.com/array/array_kits/infinium-global-screening-array/training.html

Analysis overview (R-based)
https://link.springer.com/protocol/10.1007/978-1-4939-7481-8_16

Python package to run the analysis
https://life-epigenetics-methylprep.readthedocs-hosted.com/en/latest/index.html

## Mehtylation data

The output of the service are idat files with the channel intensities. 
These files can be read with the [SeSaMe](https://www.bioconductor.org/packages/release/bioc/html/sesame.html) package and transformed to beta values
_β_ = _M_/(_M_+_U_)
Where M is the methylated allele and U the unmethylated one.

## Analysis with SeSaMe

SeSaMe is an R package, the installation and use seems straightforward:
- Install the package 
	- ```BiocManager::install("sesame")```
- Build the cahe (?)
	- ```sesameDataCache()```
- Then run the whole pipeline to get the beta values
	- Point to EPICv2 manifest
		- ```addr = sesameAnno_buildAddressFile("https://github.com/zhou-lab/InfiniumAnnotationV1/raw/main/EPICv2/hg38.tsv.gz")```
		- (same as downloading the data and reading it, but pointing to url is recommended...)
	- Use the recommended pre-processing setting QCDPB
		- ~~```betas = openSesame(idat_dir, prep='QCDPB', BPPARAM = BiocParallel::MulticoreParam(2), manifest=addr)```~~
		- ```betas = openSesame(idat_dir, prep='QC', BPPARAM = BiocParallel::MulticoreParam(2), manifest=addr)```
	- Get QC values also using openSeSame
		- ```qcs = openSesame(idat_dir, prep="", func=sesameQC_calcStats, manifest=addr)```
		- ```qcs_df<-(do.call(rbind, lapply(qcs, as.data.frame)))```
	- The `func=` option specifies the signal extraction function. It can be either be `getBetas` (DNA methylation) or `getAFs` (allele frequencies of SNP probes) or NULL (returns `SigDF`).
		- So it can also calculate allele frequencies
			- ```allele_freqs = openSesame(idat_dir, func = getAFs, prep='QCDPB') # SNP allele frequencies```

- Preprocessing applied
	- Q - mask probes of poor design
	- C - Infer channel for Infinium-I probes
	- ~~D - Dye bias correction (non-linear)~~
	- ~~P - pOOBAH, detection p-value masking using oob~~
	- ~~B - noob, background subtraction using oob~~

## Further analysis 
There is a Python suite of packages called [methylsuite](https://life-epigenetics-methylprep.readthedocs-hosted.com/en/latest/), but like [shinyEPICO](https://bioconductor.org/packages/devel/bioc/vignettes/shinyepico/inst/doc/shiny_epico.html), it doesn't support EPICv2 yet. 



# Prospectivo

# Piloto

# Retrospectivo

This modality is not included in the retrospective study.
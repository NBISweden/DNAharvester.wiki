# DNAharvester Pipeline

Welcome to the DNAharvester documentation! 

This Nextflow pipeline is designed to process and analyze 
highly degraded DNA from ancient and historical specimens. 

## Main Workflow

The pipeline takes raw FASTQ files with paired-end or single-end 
reads as input. The pipeline allows for the input of ancient, 
historical, or modern DNA data. It performs quality control 
with FastQC and MultiQC. Adapter sequences are trimmed with 
Fastp and reads are merged in the case of paired-end data. 
The processed reads are then mapped per library to a reference 
genome using one of three options: bwa-aln, bowtie2, or bwa-aln-mem 
(for details, see [Mapping](2.-Pipeline-steps#mapping)). 
To reduce spurious mapping, the pipeline allows two strategies: 

1. **Competitive mapping**: instead of mapping to the 
reference genome, processed reads can be mapped to a 
competitive reference, i.e. a FASTA file with the target 
species' reference genome and a decoy genome from a 
potentially contaminating species. Only reads that uniquely 
map to the target species' genome are retained for downstream 
analyses. 
2. **Pre-filtering with Kraken2**: before mapping to the 
reference or competitive reference genome, the reads are 
classified with Kraken2 (e.g., using a database of microbial 
genomes) and reads that get classified as contaminants are 
filtered out. 

Mapped reads are then filtered based on mapping quality and 
PCR duplicates. Optionally, reads can be filtered based on 
read length, where the threshold can be determined automatically 
by analyzing the AMBER output. Filtered BAM files per library 
can either be rescaled with mapDamage2 to account for 
post-mortem damage, or with deamstrip to trim all C→T 
transitions (for single-stranded libraries) and both C→T 
and G→A transitions (for double-stranded libraries). All the 
filtered BAM files are then merged per sample and filtered 
again for PCR duplicates to remove duplicates introduced 
during library preparation (i.e., strand duplicates). Summary 
statistics are generated per library and per sample using 
various tools, including FastQC, MultiQC, Samtools flagstat, 
and Samtools depth. Variant calling and filtering can be 
performed using bcftools, ANGSD, or both. For low-coverage 
data, random allele sampling can be performed using ANGSD. 
DNAharvester can also screen unmapped reads for pathogens 
and microbial content by mapping reads to a user-defined 
database of microbial genomes. 

Each step of the pipeline is described in detail on the 
[Pipeline steps](2.-Pipeline-steps) page. 

<img src="https://github.com/NBISweden/DNAharvester/blob/main/docs/images/DNAharvester_metromap.png"
alt="DNAharvester Main Workflow" width="900"/>

---

## Optional Workflows

### Iterative Assembly of Mitogenomes Using MIA

DNAharvester offers an optional workflow to generate consensus 
mitogenomes using the mapping-iterative assembler (MIA). See 
the [Iterative Assembly workflow](2.-Pipeline-steps#iterative-assembly) 
page for more details. 

<img src="https://github.com/NBISweden/DNAharvester/blob/main/docs/images/DNAharvester_metromap_mia.png"
alt="DNAharvester MIA Workflow" width="600"/>

### Taxonomic Identification

DNAharvester also offers an optional workflow for taxonomic 
identification by competitive mapping to a user-defined 
database of reference genomes (e.g., a database of mitogenomes 
for all animals or plants). See the 
[Taxonomic Classification workflow](2.-Pipeline-steps#taxonomic-classification) 
page for more details. 

<img src="https://github.com/NBISweden/DNAharvester/blob/main/docs/images/DNAharvester_metromap_si.png"
alt="DNAharvester TI Workflow" width="600"/>

---

## Contact

For bug reports, comments, or suggestions, please open an 
issue on [GitHub](https://github.com/NBISweden/DNAharvester/issues).

> Please note that response times may be longer around July 
and the Christmas holidays. 


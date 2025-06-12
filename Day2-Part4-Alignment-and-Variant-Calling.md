**June 2025**

*Egon A. Ozer, MD PhD (<e-ozer@northwestern.edu>)*  
*Ramon Lorenzo Redondo, PhD (<ramon.lorenzo@northwestern.edu>)*   

---

<img src="images/alignment.png" width="400"/>  

>Figure 1: Reference-based alignment example. From: _McVicar, Nathaniel et al. ArXiv [abs/1805.00106](https://doi.org/10.48550/arXiv.1805.00106) (2018)_

In this section we're going to perform reference-based alignments using bacterial sequencing reads. Alignments can be more sensitive to identifying single nucleotide variants and small insertions or deletions. This is especially the case if you have repeated sequences or mixed populations as might be the case in some viral infections. Also, if your reference is very similar to your sequenced isolate, alignment can allow for greater confidence in variant calls and direct comparisons. 

**Before we start:**

Make a directory for analysis output with your NetID (or whatever you want) in our workshop directory:

> [!NOTE]
> Replace "\<netid\>" in the commands below with your own NetID

```Shell
cd /projects/e32825

mkdir -p <netid>/alignment

cd <netid>/alignment
```

Now activate the assembly conda environment:

```Shell
conda activate /projects/e32825/condaenvs/alignment_env
```

## Section 1 - Align reads to reference sequence

We'll start with alignment of the _S. pyogenes_ reads we used in the assembly example against the reference genome using `bwa`.

```Shell
bwa mem \
  /projects/e32825/data/reference/GAS_NGAS638.fasta \
  /projects/e32825/data/bacteria_assembly/workshop_reads/GAS_1.fastq.gz \
  /projects/e32825/data/bacteria_assembly/workshop_reads/GAS_2.fastq.gz | \
  samtools view -Sbt /projects/e32825/data/reference/GAS_NGAS638.fasta.fai -F 4 - | \
  samtools sort -o GAS.sorted.bam -

samtools index GAS.sorted.bam
```

## Section 2 - Mark duplicate reads

[Duplicate reads](https://www.htslib.org/algorithms/duplicate.html) can occur due to overamplification of the squencing library with PCR or preferential amplification of a region or regions. Optical duplication is when large cluster on the sequencing flow cell are counted more than once. In either case, the result is over-representation of certain reads which can lead bias in the results. 

These steps will mark duplicate reads in the alignment so they can be accounted for in later analysis steps.

```Shell
samtools sort \
  -n -o GAS.namesort.bam GAS.sorted.bam

samtools fixmate \
  -m GAS.namesort.bam GAS.fixmate.bam

samtools sort \
  -o GAS.positionsort.bam GAS.fixmate.bam

samtools markdup \
  GAS.positionsort.bam GAS.markdup.bam

samtools index GAS.markdup.bam
```

## Section 3 - Call consensus with bcftools

We'll use [bcftools mpileup]() to generate a pileup of the alignment and pipe that to [bcftools call](https://samtools.github.io/bcftools/bcftools.html#call) to generate a [VCF](https://samtools.github.io/hts-specs/VCFv4.2.pdf) file of single nucleotide variants 

```Shell
bcftools mpileup \
  -E -Q 25 -q 30 -m 2 -a DP,SP,AD,ADF,ADR --ns 3072 \
  -f /projects/e32825/data/reference/GAS_NGAS638.fasta -Ou GAS.markdup.bam | \
  bcftools call -m -V indels -Ov --ploidy 1 - \
  > GAS.vcf
```

`mpileup` options:

Option | Explanation
--- | ---
`-E` | Recalculate per-Base Alignment Quality (BAQ)
`-Q 25` | Skip bases with BAQ < 25
`-q 30` | Skip alignments with mapping quality < 30
`-m 2` | Minimum number gapped reads for indel candidates (default)
`-a` | Add additional information to the output (see VCF link above for more info)
`--ns 3072` | Skip any reads with SAM flag 3072, i.e. marked as duplicate or supplementary

`call` options:

Option | Explanation
--- | ---
`-m` | Multiallelic base caller 
`-V indels` | Skip indel sites (only output SNVs)
`-Ov` | Output uncompressed VCF-format file
`--ploidy 1` | Assume reference is haploid


## Section 4 - Generate consensus sequence

This [script](https://github.com/egonozer/bcftools_filter) uses the output of the VCF file to generate a consensus sequence based on the reference. 

```Shell
perl /projects/e32825/Scripts/bcftools_filter.pl \
  -f /projects/e32825/data/reference/GAS_NGAS638.fasta \
  -h \
  -o GAS \
  GAS.vcf \
  > GAS.consensus.fasta \
  2> GAS.bcftools_filter_log.txt
```

## Section 5 - Alternative approach: Snippy

[Snippy](https://github.com/tseemann/snippy) is a nice "all-in-one" pipeline for generating alignments and using those alignments to determine variants. If you supply a genbank file as the reference sequence, the program will also annnotate the variants, i.e. call synonymous, non-synonymous, or frameshift. This works well for single alignments and annotating variants, but is a little harder to work with for phylogenetic analyses of multiple sequences (YMMV).

**Commands**

> <img src="images/warn.png" width="25" /> Run this command as a Slurm job script.

<i>**snippy.sh**</i>

```Shell
#!/bin/bash
#SBATCH --job-name="snippy"
#SBATCH -A e32825
#SBATCH -p short
#SBATCH -t 01:00:00
#SBATCH -N 1
#SBATCH --ntasks-per-node=12
#SBATCH -o snippy.out
#SBATCH -e snippy.err

eval "$(conda shell.bash hook)"
conda activate /projects/e32825/condaenvs/alignment_env

snippy \
	--outdir GAS_snippy \
	--reference /projects/e32825/data/reference/GAS_NGAS638.gbk \
	--R1 /projects/e32825/data/bacteria_assembly/workshop_reads/GAS_1.fastq.gz \
	--R2 /projects/e32825/data/bacteria_assembly/workshop_reads/GAS_2.fastq.gz \
	--cpus 12
```

**Settings**

Setting | Description
--- | ---
`--outdir` | Name of the directory the output files will go into. You'll get an error if this directory already exists
`--reference` | Genome sequence to use as an alignment reference. Can be fasta or genbank file.
`--R1` & `--R2` | Paired-end read files
`--cpus` | Number of compute cores to use.

For more detail on settings, visit <https://github.com/tseemann/snippy> or run `snippy --help`

**Outputs**

_Adapted from <https://github.com/tseemann/snippy>. Follow the link to see the full list of output files._

Extension | Description
----------|--------------
.tab | A simple [tab-separated](http://en.wikipedia.org/wiki/Tab-separated_values) summary of all the variants
.html | A [HTML](http://en.wikipedia.org/wiki/HTML) version of the .tab file for viewing in a web browser like Chrome or Safari
.bam | The alignments in [BAM](http://en.wikipedia.org/wiki/SAMtools) format. Includes unmapped, multimapping reads. Excludes duplicates.
.bam.bai | Index for the .bam file
.aligned.fa | A version of the reference but with `-` at position with `depth=0` and `N` for `0 < depth < --mincov` (**Note: snippy manual says this file "does not have variants," but in the current version 4.6.0 it does incorporate the single nucleotide variants**)
.consensus.fa | A version of the reference genome with *all* variants instantiated (substitutions and indels), but no masking of positions under minimum depth
.consensus.subs.fa | A version of the reference genome with *only substitution* variants instantiated, but no masking of positions under minimum depth
.log | A log file with the commands run and their outputs

To view the Snippy html output, you can download it from the GitHub site here: [snippy output](https://github.com/NU-CPGME/ims_workshop_2025/tree/main/example_output/snippy)


## Section 6 - On-your-own exercises 

Example bacterial reads for practicing alignments are here: `/projects/e32825/data/bacteria_alignment/on_your_own_reads`

These are all sequences of <i>Pseudomonas aeruginosa</i> isolates. You can use the sequence for strain PAO1 found in the `/projects/e32825/data/reference` directory as an alignment reference.

Some questions to explore:

1. Can you combine all the steps into a single Slurm script?
2. How would you use a Slurm array script to run multiple viral consensus sequences simultaneously? 
3. Strains **PA_B** and **PA_C** were isolated from the same infection several days apart. How can you compare alignment results to identify mutations that arose over this time?
4. Strain **PA_E** is a deletion mutant of another strain **TB1**. The commplete genome sequence of **TB1** can be found in the `data/reference` directory. Can you determine what the deletion was? Are there any apparent off-site mutations?

---

# [Back to table of contents](Home)

---

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
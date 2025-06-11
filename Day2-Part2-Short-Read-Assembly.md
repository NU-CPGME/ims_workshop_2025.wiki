**June 2025**

*Egon A. Ozer, MD PhD (<e-ozer@northwestern.edu>)*  
*Ramon Lorenzo Redondo, PhD (<ramon.lorenzo@northwestern.edu>)* 

----

In this section we are going to go through a *de novo*  genome assembly pipeline one step at a time to understand the process.

**Before we start:**

Make a directory with your NetID (or whatever you want) in our workshop allocation:

> [!NOTE]
> Replace "\<netid\>" in the commands below with your own NetID

```Shell
cd /projects/e32825

mkdir -p <netid>/assembly

cd <netid>/assembly
```

Now activate the assembly conda environment:

```Shell
conda activate /projects/e32825/condaenvs/short_assembly_env
```

Read files for working on assemblies can be found here: `/projects/e32825/data/bacteria_assembly/workshop_reads`


## Section 1 - Checking read counts

```Shell
perl /projects/e32825/Scripts/fastq_stats.pl \
  -p /projects/e32825/data/bacteria_assembly/workshop_reads/GAS \
  > GAS.read_stats.untrimmed.txt

```

`-p`: Gives the path and the prefix for the reads (i.e. `GAS_1.fastq.gz` and `GAS_2.fastq.gz`)


## Section 2 - Downsampling

For *de_novo* assemblies very deep read coverages can result in increased analysis time with either little to no improvement in assembly quality, and sometime worse quality as a result of compounding random errors. It is sometime beneficial to reduce read coverage to 60 - 100x. 

For this example we'll downsample to 40x for faster assembly.

```Shell
perl /projects/e32825/Scripts/downsample_paired.pl \
  -p GAS_ds \
  -g 1790000 \
  -f 40 \
  -o \
  /projects/e32825/data/bacteria_assembly/workshop_reads/GAS_1.fastq.gz \
  /projects/e32825/data/bacteria_assembly/workshop_reads/GAS_2.fastq.gz 

```

`-p` Output file prefix

`-g` Estimated genome size, in bp

`-f` Fold coverage to outpt

`-o` Guarantees output, even if the input read set is less than the value given to `-f`

## Section 3 - Species estimation using Kraken

Sometimes what we think we're sequencing isn't what we actually get. This can be due to sample contamination or mix-up or misidentification. To get a quick assessment of the sequence species, we'll use [Kraken](https://ccb.jhu.edu/software/kraken/) and the MiniKraken 8GB database. This program and database is usually used for identifying species in metagenomic sequencing experiments, but here we're using it to quickly confirm the species in a single (hopefully!) genome sequencing experiment. 

This command loads the kraken database into memory, then compares the reads against the database to produce a report of the percentage of reads assigned to each level:

```Shell
export KRAKEN_DEFAULT_DB="/projects/e32825/Databases/kraken_db/minikraken_20171019_8GB"
kraken \
    --preload --threads 1 --fastq-input --gzip-compressed \
    --paired GAS_ds_1.fastq.gz GAS_ds_2.fastq.gz \
    | kraken-report - > GAS.kraken_report.txt
```

This small script distills the kraken report down to the top species-level assignment and percentage of reads assigned to the species. 

```
perl /projects/e32825/Scripts/kraken-topspecies.pl \
  GAS.kraken_report.txt GAS \
  > GAS.kraken_topspecies.txt
```

## Section 4 - Read trimming

Before we assemble, we'll do some very light read trimming. This step removes any Illumina adapter sequences that may have made it into the reads due to read-through of short library fragments. These adapter sequences can sometimes get incorporated into your assembly and cause misassemblies. Better to take the time to remove them prior to assembly. 

We are going to use [fastp](https://github.com/OpenGene/fastp) to perform the trimming step. Fastp can perform a number of functions including adapter removal as well remove low-quality sequences from the reads. 

_Commands_ 

```Shell
fastp \
    --in1 GAS_ds_1.fastq.gz --in2 GAS_ds_2.fastq.gz \
    --out1 GAS_trimmed_paired_1.fastq.gz --unpaired1 GAS_trimmed_unpaired_1.fastq.gz \
    --out2 GAS_trimmed_paired_2.fastq.gz --unpaired2 GAS_trimmed_unpaired_2.fastq.gz \
    -h GAS_fastp.html -j GAS_fastp.json \
    -w 1
```    
_Settings Used_

Setting | Descripton
--- | ---
`--in1 / --in2` | Input read files
`--out1 / --out2` |  Paired output read files
`--unpaired1 / --unpaired2` | Singleton read files (only one of the paired reads passed filters)  
`-h` | Filtering and trimming report, html format
`-j` | Filtering and trimming reoprt, json format
`-w` | Number of parallel threads to use
   

See [fastp manual](https://github.com/OpenGene/fastp/blob/master/README.md) for more detail on settings and other options.

_Outputs_

Files | Description
--- | ---
`GAS_trimmed_paired_1.fastq.gz` & `_2.fastq.gz` | Paired reads remaining after trimming
`GAS_trimmed_unpaired_1.fastq.gz` & `_2.fastq.gz` | Unpaired reads remaining after trimming 
`GAS_fastp.html` | Filtering and trimming report. Can view with Firefox or other web browser

You can download an example of the fastp html output for this read set from the Workshop GitHub site here:

[GAS_fastp.html](https://github.com/NU-CPGME/ims_workshop_2025/blob/main/example_output/fastp/GAS_fastp.html)

Click the download button in the top right of the box and then open the downloaded file with a web browser. 

## Section 5 - Checking post-processing read counts

We will only be using the paired read outputs in the next steps, so we'll count those. 

```Shell
perl /projects/e32825/Scripts/fastq_stats.pl -p GAS_trimmed_paired > GAS.read_stats.trimmed.txt

```

## Section 6 - Assemble with SPAdes

Now we'll generate a _de novo_ whole genome assembly from our trimmed reads. For this we'll use the assembler [SPAdes](https://cab.spbu.ru/software/spades/) ([Github site](https://github.com/ablab/spades)).  


> [!WARNING] 
> This step takes too many resources and is too slow to do in the login node. We'll submit a batch script for this instead.

```
nano spades.sh
```

Copy and paste the below code into the file you just opened on Quest using nano

*spades.sh*

```Shell
#!/bin/bash
#SBATCH --job-name="spades"
#SBATCH -A e32825
#SBATCH -p short
#SBATCH -t 00:30:00
#SBATCH -N 1
#SBATCH --ntasks-per-node=12
#SBATCH -o spades.out
#SBATCH -e spades.err

eval "$(conda shell.bash hook)"
conda activate /projects/e32825/condaenvs/short_assembly_env

spades.py \
    -o GAS_spades \
    -1 GAS_trimmed_paired_1.fastq.gz \
    -2 GAS_trimmed_paired_2.fastq.gz \
    --isolate \
    -t 12 --cov-cutoff auto \
    | tee GAS_spades_output.txt

```

Close and save the document, then submit the job request: 

```Shell
sbatch spades.sh
```

> [!TIP]
> If you're impatient like me, you can watch the output of a Slum job after the job has started (check using the `squeue --me` or `my_squeue` command). To follow along, just use the `-f` option of the `tail` command to view the `spades.out` file as it is being filled:
>
> ```Shell
> tail -f spades.out
> ```
>
> To stop printing the file to the screen, press the `control` and `c` keys together.

**Outputs**

All of the output files can be found in the `GAS_assembly` folder. There are a lot of files in there, so we're just going to pick a few of the most relevant to describe.

Files | Description
--- | ---
`contigs.fasta` | Assembly contig sequences.
`scaffolds.fasta` | Scaffold sequnences. Scaffolds consist of contigs joined by N's at sites with paired reads support.
`spades.log` | Log file. Useful for troubleshooting poor or failed assemblies.
`assembly_graph.fastg` | Graph of assembly showing contig connections. Can be useful for assembly quality assessment. 


## Section 6 - Remove sequence contamination

Here we'll use the [NCBI foreign contammination screen](https://github.com/ncbi/fcs) `fcsadaptor` to remove any non-pathogen or sequencing adapter contamination. Running the reads through `fastp` above should have done most of this, but there's sometimes a bit remaining.

This program is in a singularity container, so we'll activate the singluarity module on Quest.

```Shell
module load singularity

mkdir -p GAS_fcsadaptor

/projects/e32825/Applications/fcsadaptor/run_fcsadaptor.sh \
    --fasta-input GAS_spades/contigs.fasta \
    --output-dir GAS_fcsadaptor \
    --prok \
    --container-engine singularity \
    --image /projects/e32825/Applications/fcsadaptor/fcs-adaptor.sif
```

Then we'll run a script that takes any identified contamination and removes it from the sequences.

```Shell
perl /projects/e32825/Scripts/ncbi_fcsadaptor_contamination_filter.pl \
    -f GAS_spades/contigs.fasta \
    -c GAS_fcsadaptor/fcs_adaptor_report.txt \
    > GAS_fcsadaptor/contigs_fixed.fasta
```

## Section 7 - Filter the final assembly

This step aligns the reads back to the assembly to identify any sequences with low coverage that are more likely to be contamination and removes any sequences smaller than 200 bp. 

```Shell
perl /projects/e32825/Scripts/assembly_qc_filter.pl \
    -c GAS_fcsadaptor/contigs_fixed.fasta \
    -1 GAS_trimmed_paired_1.fastq.gz \
    -2 GAS_trimmed_paired_2.fastq.gz \
    -m 5 -l 200 -t 1 \
    -o GAS > GAS.qc_filter_stats.txt
```

## Section 8 - Assembly quality assessment

Here we'll use [CheckM](https://ecogenomics.github.io/CheckM/) to estimate assembled genome completeness and contamination. Again this is a slow one so we'll submit it as a Slurm job.

```
nano checkm.sh
```

*checkm.sh*

```Shell
#!/bin/bash
#SBATCH --job-name="checkm"
#SBATCH -A e32825
#SBATCH -p short
#SBATCH -t 00:30:00
#SBATCH -N 1
#SBATCH --ntasks-per-node=12
#SBATCH -o checkm.out
#SBATCH -e checkm.err

eval "$(conda shell.bash hook)"
conda activate /projects/e32825/condaenvs/short_assembly_env

echo -e "GAS\tGAS.filtered_sequences.fasta" > GAS.checkm_source.txt
export CHECKM_DATA_PATH=/projects/e32825/Databases/checkm_database

checkm lineage_wf \
  -t 12 \
  --tab_table \
  -f GAS.checkm_results.txt \
  GAS.checkm_source.txt \
  GAS_checkm
```

```
sbatch checkm.sh
```

Results will be summarized in the `GAS.checkm_results.txt` file. The ones to pay attention to are the *Completeness*, *Contamination*, and *Strain heterogeneity* values. 

From the [CheckM wiki](https://github.com/Ecogenomics/CheckM/wiki/Reported-Statistics#qa):


> Category | Description
> --- | ---
> Completeness | Estimated completeness of genome as determined from the presence/absence of marker genes and the expected collocalization of these genes.
> Contamination | Estimated contamination of genome as determined by the presence of multi-copy marker genes and the expected collocalization of these genes.
> Strain Heterogeneity | Estimated strain heterogeneity as determined from the number of multi-copy marker pairs which exceed a specified amino acid identity threshold (default = 90%). High strain heterogeneity suggests the majority of reported contamination is from one or more closely related organisms (i.e. potentially the same species), while low strain heterogeneity suggests the majority of contamination is from more phylogenetically diverse sources.

The results also include a *Marker lineage* category showing the taxonomic rank of that the above measures of completeness, contamination, and strain heterogenetity are based on.

## Section 9 - Assembly characteristics

Running CheckM can take up to 10 minutes to complete, so while that is running we'll perform some other measures of assembly quality. Assembly quality assement includes, but is not limited to, determination of the total number of contigs or scaffolds, the total length of the sequence, and the GC content. 

* Low numbers of contigs usually indicate a pretty good assembly where many unambiguous connections could be made. High numbers of contigs may indicate low read coverage or possible genome or read contamination from another source (though not always)
* Total contig length (sum of the lengths of all contigs) should be compared to the expected genome size of the species or organism. [NCBI Genome](https://www.ncbi.nlm.nih.gov/genome/) is a good source of expected genome sizes. 
* Percent GC content (i.e. the percentage of the sequence that is either cytosine or guanine bases) should also be compared to the expected genome GC content. 
* N50 is length of the contig such that contigs that length or longer account for >= 50% of the total assembly size. A small N50 value may indicate a more fragmented assembly.

_Commands_

```Shell
quast GAS.filtered_sequences.fasta \
  -r /projects/e32825/data/reference/GAS_NGAS638.fasta \
  -t 1
```

_Settings_

_Settings Used_

Setting | Descripton
--- | ---
`SA_spades/contigs.fasta` | Path to the input assembly file
`-r` |  Reference genome sequence file (OPTIONAL, see * below)
`-t` | Number of parallel threads to use

\* Using a reference genome for comparision with the `-r` setting is optional, but can be used to determine possible misassemblies. Just be warned that if your reference genome sequence is not very closely related, you may end up with a number of false-positive missassembly warnings. _Caveat emptor_. 

_Outputs_

By default, outputs will be put into a directory called "quast_results". Here are a few of the output files worth noting:

Files | Description
--- | ---
`report.html` | A report file that can be opened in a web browser like Chrome or Safari.
`report.pdf` | A pdf version of the assembly report
`report.tsv` | A tab-separated version of the report table that can be viewed in a spreadsheet program like Excel or in a text editor

Examples of the quast output files can be found on the workshop GitHub site here:
[Quast Results](https://github.com/NU-CPGME/ims_workshop_2025/tree/main/example_output/quast)

## Section 10 - On-your-own exercises 

We have provided some other bacterial sequence reads for you to practice these steps on at your leisure. These sets of sequence reads can be found here: `/projects/e32825/data/bacteria_assembly/on_your_own_reads`

Some questions to explore as you are practicing:

1. How does species identification by Kraken compare to identification by CheckM?
2. Can you combine all the steps into a single Slurm script?
3. How would you use a Slurm array script to perform multiple assemblies simultaneously? 

---

# [Back to table of contents](Home)


---
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
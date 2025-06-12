**June 2025**

*Egon A. Ozer, MD PhD (<e-ozer@northwestern.edu>)*  
*Ramon Lorenzo Redondo, PhD (<ramon.lorenzo@northwestern.edu>)*   

---

**Before we start:**

Make a directory for analysis output with your NetID (or whatever you want) in our workshop directory:

> [!NOTE]
> Replace "\<netid\>" in the commands below with your own NetID

```Shell
cd /projects/e32825

mkdir -p <netid>/covid

cd <netid>/covid
```

Now activate the assembly conda environment:

```Shell
conda activate /projects/e32825/condaenvs/covid_assembly_env
```

## Introduction

In this section we'll produce a consensus sequence for a viral genome sequence generated using overlapping PCR amplicons (Figure below). This means some portions of the reads may contain the PCR primer binding sites which will have sequences matching the primer sequences rather than the sequence of the virus you are studying. Other portions of reads from a neighboring amplicon site will have the same regions sequenced but as they are between the primer sites, these sequences will reflect the true virus sequence (hopefully!). So we need to trim primer sequences from the reads after alignment to avoid missing variants.

<img src="images/tiled_amplicons.png" width=300 />

> Figure. Representation of tiled amplicon sequencing strategy. Bright red small boxes are primer binding sites and darker red strips between them represent amplified sequences. 

In this example we'll perform alignment and variant calling of a SARS-CoV-2 viral genome.


## Section 1 - Align reads to reference

### Section 1.1 - Align with short (Illumina) reads

Align reads to the reference sequence using `bwa mem` and use `samtools view` and `samtools sort` to generate a sorted alignment file in the bam binary format. We're going to use piping (the `|` character) to send the output of one command directly into the input of the next command. This saves storage space and time. Just don't forget to include the `-` dash character in the next command to let the program know to expect its input to come from the previous command. The last command `samtools index` creates a small index file (ending with `.bai`) that needs to be with the bam file in order for other programs to access it.

Throughout this example we are using reference sequences and primers obtained from the [ARTIC project](https://github.com/artic-network/artic-ncov2019). 

**Commands**

```Shell
bwa mem \
    /projects/e32825/Applications/artic-ncov2019/primer_schemes/nCoV-2019/V5.3.2/SARS-CoV-2.reference.fasta \
    /projects/e32825/data/covid/workshop_reads/cov_ws_01_1.fastq.gz \
    /projects/e32825/data/covid/workshop_reads/cov_ws_01_2.fastq.gz | \
    samtools view -bS -F 4 - | \
    samtools sort -o cov_ws_01_sorted.bam -
samtools index cov_ws_01_sorted.bam

```

**Settings**

`bwa` 

Setting | Description
--- | ---
`mem` | Use the BWA-MEM algorithm for the alignment. This is best for short reads produced by Illumina. 
\<reference file> | A reference sequence in fasta format. Usually you need to index the reference file using `bwa index <reference file>` before running the alignment, but we're providing a pre-indexed reference to save time.

See the bwa manual <http://bio-bwa.sourceforge.net/bwa.shtml> for more detail on settings. 

`samtools`

Command | Setting | Description
--- | --- | ---
`view` |`-b` | Output bam-formatted file
`view` | `-S` | Input is sam-formatted file
`view` | `-F` | Filter output. In this case '4' means do not output reads that don't have any alignments to the reference. This saves some disk space.
`sort` | `-o` | Name of the file to output

See the samtools manual <http://www.htslib.org/doc/samtools.html> for more detail on settings

**Outputs**

File | Description
--- | ---
cov_ws_01_sorted.bam | Alignment file in bam binary format
cov_ws_01_sorted.bam.bai | Alignment index file

### Section 1.2 - Align long (Nanopore) reads

If you are using long reads generated on the Nanopore sequencer this first step is fairly similar to using short reads, but we will use `minimap2` instead of `bwa` to do the alignment. 

```Shell
minimap2 \
  -x map-ont -a \
  /projects/e32825/Applications/artic-ncov2019/primer_schemes/nCoV-2019/V5.3.2/SARS-CoV-2.reference.fasta \
  /projects/e32825/data/covid/workshop_reads/cov_nanopore.fastq.gz > cov_nanopore.sam

samtools view -bS -F 4 cov_nanopore.sam > cov_nanopore.bam

samtools sort -o cov_nanopore_sorted.bam cov_nanopore.bam

samtools index cov_nanopore_sorted.bam

```

**Settings**
Setting | Description
--- | ---
`-a` | Output SAM-formatted file
`-x map-ont` | Preset for nanopore alignments

>[!NOTE]
> The `map-ont` setting was optimized for alignment of older, more error-prone nanopore reads against a reference. These reads were generated using an older R9.4.1 flowcell. Newer nanopore flowcells and basecallers are much more accurate. When aligning reads produced using R10.4.1 flowcells with high- or super-accuracy basecalling, you'll most likely use the `lr:hq` setting instead.

## Section 2 - Trim primers

Trim amplification primers from the reads in the alignment using iVar. 

**Commands**

```Shell
ivar trim \
    -q 20 \
    -i cov_ws_01_sorted.bam \
    -b /projects/e32825/Applications/artic-ncov2019/primer_schemes/nCoV-2019/V5.3.2/SARS-CoV-2.scheme.bed \
    -p cov_ws_01.trimmed
samtools sort -o cov_ws_01.trimmed_sorted.bam cov_ws_01.trimmed.bam
samtools index cov_ws_01.trimmed_sorted.bam

```

**Settings**

`ivar`

Command | Setting | Description
--- | --- | ---
`trim` | `-q` | Minimum sliding window quality threshold
`trim` | `-i` | Input alignment file, in bam format
`trim` | `-b` | File containing coordiinates of primer binding sites along the reference genome, in [BED](https://en.wikipedia.org/wiki/BED_(file_format)) format. 
`trim` | `-p` | Prefix of output files

Review the iVar manual <https://andersen-lab.github.io/ivar/html/manualpage.html> if you want more detail about commands and settings.

**Outputs**

File | Description
--- | ---
cov_ws_01_trimmed_sorted.bam | Alignment file in bam binary format with primer sequences trimmed from reads
cov_ws_01_trimmed_sorted.bam.bai | Alignment index file

## Section 3 - Variant calling

Use iVar to generate a table of variants as well as a consensus genome sequence. We'll first use `samtools mpileup` to generate a [pileup file](http://samtools.sourceforge.net/pileup.shtml) of read base calls at each position along the reference. This pileup file will be used as input to iVar.

**Commands**

_Command 3.1_: Generate pileup file

```Shell
samtools mpileup \
    -aa \
    -A \
    -d 0 \
    -Q 0 \
    --reference /projects/e32825/Applications/artic-ncov2019/primer_schemes/nCoV-2019/V5.3.2/SARS-CoV-2.reference.fasta  \
    cov_ws_01.trimmed_sorted.bam \
    > cov_ws_01.pileup.txt

```

_Command 3.2_: Call variants based on pileup output

```Shell
ivar variants \
    -p cov_ws_01.variants \
    -t 0.03 \
    < cov_ws_01.pileup.txt

```

_Command 3.3_: Generate consenus sequence based on pileup output

```Shell
ivar consensus \
    -m 10 \
    -q 20 \
    -t 0 \
    -p cov_ws_01.consensus \
    < cov_ws_01.pileup.txt

```
**Settings**

`samtools mpileup`

Setting | Description
--- | ---
`-aa` | Output base calls at absolutely all genome positions, even those with no aligned reads
`-A` | Do not discard anomalous pairs, i.e. pairs of reads where only one aligned to the reference
`-d` | Maximmum read depth. Setting to '0' disables limit
`-Q` | Minimum read base quality. Setting to '0' disables limit. We're going to filter in iVar.
`--reference` | Reference genome sequence, in fasta format

`ivar`

Command | Setting | Description
--- | --- | ---
`variants` | `-p` | Output file prefix 
`variants` | `-t` | Minimum frequence threshold to call variants. '0.03' means at least 3% of reads covering a position must be different than the reference base to be output. 
`consensus` | `-m` | Minimum read depth to call consenus
`consensus` | `-q` | Minimum quality score threshold to count base
`consensus` | `-t` | Minim frequency threshold to call consensus. '0' means that the most common base at a position will be called the consensus.
`consensus` | `-p` | Output file prefix

**Outputs**:

File | Description
--- | ---
cov_ws_01.variants.tsv | Tab-delmited file showing variants and their read support
cov_ws_01.consensus.fa | Consensus genome sequence including all variants passing filters

You can view in the variants.tsv file in your terminal using `less COV1650.variants.tsv` or in a text editor or you can open it in Excel. These are the columns in the file:

1. REGION: Reference sequence name
2. POS: Position in the reference
3. REF: Base in the reference sequence
4. ALT: Base in the sequenced genome (ALTernate)
5. REF_DP: Number of reads with the reference base
6. REF_RV: Number of reference base reads aligning in the reverse orientation
7. REF_QUAL: Average quality of the reference bases
8. ALT_DP: Number of reads with the alternate base
9. ALT_RV: Number of alternate bases on reverse reads
10. ALT_QUAL: Average quality of the alternate bases
11. ALT_FREQ: Frequency (proportion) of the alternate base
12. TOTAL_DP: Total read depth at this position
13. PVAL: p-value of Fisher's exact test
14. PASS: "True" if p-value <= 0.05

The file also includes the columns "GFF_FEATURE", "REF_CODON", "REF_AA", "ALT_CODON", and "ALT_AA" but these will be empty because we didn't give any annotation information to `ivar variants`. 

## Section 5 - Assessing variants with Nextclade

There are some command line tools that can be used to call SARS-CoV-2 lineages from consensus sequence assemblies, but honestly the online tool [Nextclade](https://clades.nextstrain.org/) is generally more up-to-date and easier to use.

Getting your data in to Nextclade is a snap, too.

Here we'll use a pre-made file of assemblies from all of the read sets in the <i>**workshop**</i> directory

First, clear your terminal so it's easier to copy and paste:

```Shell
clear
```

Output the consensus.fa sequence results to the terminal.

```Shell
cat /projects/e32825/data/covid/workshop_reads/workshop_assemblies.fasta
```

Highlight all the sequences and copy (ctrl-v or command-v).

Now navigate to [https://clades.nextstrain.org/](https://clades.nextstrain.org/) in your browser and in the "Provide sequence data" box click "Text" and paste your copied sequences into the box.

<img src="images/Nextclade_1.png" width="100%" />

Make sure the "SARS-CoV-2" dataset is selected in the "Select reference dataset" box. Sometimes Nextclade will pick something weird like "SARS-CoV-2 (BA.2)" which will make your results a little funky.

<img src="images/Nextclade_2.png" width="100%" />

Click the "Run" button to view your results. These can be exported as a .csv or .tsv file that can be imported into Excel or other programs as well.

<img src="images/Nextclade_4.png" width="100%" />


## Viewing alignments with Tablet <img src="images/tablet.png" width="50" />

You can look at bam-formatted alignment files right in your Terminal using the command `samtools view cov_ws_01.trimmed.sorted.bam | less`. Make sure you're piping the output to `less` or else you'll fill your Terminal with thousands of lines. Just a little hint if this happens: you can interrupt a process in your Terminal before it finishes using the _Ctrl-C_ keys.

An easier way to visualize aligments in bam files is using a program like [Tablet](https://ics.hutton.ac.uk/tablet/):

1. Copy the reference sequence file into this directory to make it easier to find in Tablet:

```Shell
cp /projects/e32825/Applications/artic-ncov2019/primer_schemes/nCoV-2019/V5.3.2/SARS-CoV-2.reference.fasta . 
```

> [!IMPORTANT]
> For this workshop, you have 3 possible options for using Tablet for viewing alignments:
> 1. If you are using your own computer, you can install Tablet using the link above. You will then have to use `rsync`, FileZilla, or Cyberduck to download the .bam alignment file and reference sequence file from Quest to open in Tablet on your computer
> 2. If you have a Mac or Linux computer, you can log into Quest with X11 port forwarding. This will allow you to run Tablet directly on Quest and forward the graphical output to your computer. To do so, you have to have logged into Quest like so: `ssh -Y <netid>@login.quest.northwestern.edu`. If you're on a Mac, you will also need to install XQuartz first. You can download and install from here: [XQuartz](https://www.xquartz.org/) 
> 3. You can use the FastX Client to log into Quest. FastX is already installed on all of the Galter classroom computers. If you'd like to install on your own computer, you can download it from here: [FastX](https://www.starnet.com/download/fastx-client). Click "Details" below for setup instructions:

<details>

> **Step 1.** Click the "+" button in the top left of the window to add a new connection
>
> <img src="images/fastx1.png" width="50%"/>
>
> **Step 2.** Enter the Quest login details in the popup and click OK
>
> <img src="images/fastx2.png" width="50%"/>
>
> **Step 3.** Double click the Quest bookmark to open the connection to Quest
>
> **Step 4.** Click the "+" button in the top left again. 
>
> <img src="images/fastx3.png" width="50%"/>
>
> **Step 5.** Click the "Gnome" button to open the Quest desktop environment
>
> <img src="images/fastx4.png" width="50%"/>
>
> **Step 6.** Click the "Activities" button in the desktop window to open the sidebar, then open the "Terminal". 
>
> <img src="images/fastx5.png" width="50%"/>

</details>

2. In the Terminal window in the FastX Quest desktop (or in your own terminal if you have an X11 connection to Quest) activate the `tablet_env` conda environment, then open Tablet:

```Shell
conda activate /projects/e32825/condaenvs/tablet_env
tablet

```

3. In Tablet use the "Open Assembly" button in the to left to select your files. To view an alignment file, you'll need to give Tablet two files: 1) the alignment bam file, <i>**cov_ws_01.trimmed.sorted.bam**</i> (make sure its .bai index file is in the same directory as the .bam file) and 2) the reference fasta sequence we used, <i>**SARS-CoV-2.reference.fasta**</i>.

    <img src="images/tablet_select.png" width="100%" />

4. Once loaded, select the sequence you want to view in the left bar. Since our reference file only had one sequence, there is only one entry in the list.
5. Let's examine one variant location from the variants file. There was one variant identified at position 8,393. You could drag the window over to this position, but it's easier to use the "Jump to Base" function in the top bar. Select "Jump to Base", type "8393" into the box, and click "Padded Jump".  

    <img src="images/tablet_jump.png" width="100%" />

6. Make sure you have the "Tag Variants" coloring scheme selected in the "Visual" portion of the top bar to quickly see variants in the aligned reads relative to the reference sequence.

    <img src="images/tablet_loaded.png" width="100%" />

7. Now open the nanopore long read alignment file <i>**cov_nanopore_sorted.bam**</i>. What do you notice is different? 

Using Tablet can be helpful for quickly visualizing and validating important or suspicious variants in read alignments. 

## Section 9 - On-your-own exercises 

We have provided example SARS-CoV-2 sequence reads for you to practice on: `/projects/e32825/data/covid/on_your_own_reads`

Some questions to explore as you are practicing:

1. Can you combine all the steps into a single Slurm script?
2. How would you use a Slurm array script to run multiple viral consensus sequences simultaneously? 

---

# [Back to table of contents](Home)

---

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
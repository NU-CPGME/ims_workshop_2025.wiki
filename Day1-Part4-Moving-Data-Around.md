**February 2025**

*Egon A. Ozer, MD PhD (<e-ozer@northwestern.edu>)*  
*Ramon Lorenzo Redondo, PhD (<ramon.lorenzo@northwestern.edu>)*  

---

## Section 1 - File browsers

This is probably the most familiar way you can move files around between your computer or fsmresfiles and Quest. These browsers allow you to access and browse Quest's filesystem in a graphical fashion and allows you to drag and drop files or folders back and forth. This works pretty well in most cases.

Options:

<img src="images/cyberduck-icon-384.png" width="40"/>[Cyberduck](https://cyberduck.io/) (This one is pretty and free to use, but will keep asking you for money)

<img src="images/95988_filezilla_icon.png" width="40">[FileZilla](https://filezilla-project.org/) (This one is just free)

## Section 2 - Rsync

This is my most-used function for moving data around between my computer, Quest, and fsmresfiles. One of its greatest strengths is its ability to pick up a transfer that was interrupted and its ability to detect differences between the source and destination so that only files not already at the destination will be transferred.

The general structure of the command is;
 `rsync -a -L --progress [source] [destination]`

`-a`: The `a` stands for "archive". Provides a lot of settings in the background for maintaining dates and other file information when transferring

`-L`: Copies links. Adding this option will convert linked files (created using `ln -s`) at the source into the full file at the desitnation, but with the file at the destination will have the same name as the link on the source and not necessarily the original file name. 

`--progress`: Provides output on the progress of the transfer

You can use rsync to move files and directories on your own computer. If you want to transfer back and forth between a remote server (like Quest), you'll have to put your NetID (or other login if its not Quest), an ampersand (`@`) and the server address before the source or destination path and separate it with a colon `:`. For example: `abc123@quest.it.northwestern.edu:/path/to/directory/file.txt`

### Section 2.1 - Rsync examples

Transferring all reads files in a directory on your computer into a directory on Quest:

```
rsync -a -L --progress /home/reads/*.fastq.gz abc123@quest.it.northwestern.edu:"/projects/e32825/reads_test/"
```

Downloading all fasta files in directory on Quest into the current folder on your computer (i.e. a period `.` to indicate the current working directory from which you are running the `rsync` command):

```
rsync -a -L --progress abc123@quest.it.northwestern.edu:"/projects/e32825/results/*.fasta" .
```

Moving the entire directory from Quest to your computer:

```
rsync -a -L --progress <abc123@quest.it.northwestern.edu:"/projects/e32825/results" .
```

*NOTE FOR QUEST*: You cannot access an external server using rsync on Quest (or at least I haven't figured out how to do it). You should always run rync in a terminal on your own computer whether transferring to or from Quest.


## Section 3 - Onedrive

The more you can avoid Onedrive or SharePoint for storing or transferring data to and from Quest, the better. There are some options for uploading and downloading to your own computer like [rclone](https://rclone.org/) or [Globus](https://services.northwestern.edu/TDClient/30/Portal/KB/ArticleDet?ID=1969), but I don't find them very straightforward or easy to navigate. You're probably best off downloading from OneDrive to your own computer and then using `rsync` or a server browser program like FileZilla or CyberDuck to transfer. 

## Section 4 - NCBI Genbank and SRA


For genome or gene sequence information, use [NCBI Datasets](https://www.ncbi.nlm.nih.gov/datasets/docs/v2/command-line-tools/download-and-install/). Use a web browser to find sequence information on NCBI [Genomes](https://www.ncbi.nlm.nih.gov/home/genomes/), [Taxonomy](https://www.ncbi.nlm.nih.gov/taxonomy), or other databases. 

### Section 4.1 -  Genome download instructions (Genbank)

Activate the `ncbi_datasets_env` Conda environment (including the conda-forge package `ncbi-datasets-cli`):
```
conda activate /projects/e32825/condaenvs/ncbi_datasets_env
```

Download a single genome sequence with gene and protein sequences and annotations:
```
datasets download genome accession GCF_000006765.1 \
  --filename PAO1.zip \
  --include genome,cds,protein,gbff
```

Download all genome sequences for a species
```
datasets download genome taxon "Human respiratory syncytial virus" \
  --filename RSV.zip
```

### Section 4.2 - Sequence read download instructions (SRA)

Online instructions here: [https://www.ncbi.nlm.nih.gov/sra/docs/sradownload/](https://www.ncbi.nlm.nih.gov/sra/docs/sradownload/)

Use a web browser to search [SRA](https://www.ncbi.nlm.nih.gov/sra) for run IDs. 

As an example, we'll first search for all sequence reads of respiratory syncytial virus (RSV) type B send the results to the SRA Run Selector for further filtering: 

<img src="images/SRA_screenshot_1.png">

In SRA Run Selector, we can further filter the reads to only include those that were sequenced on an Illumina platform from isolates from Switzerland:

<img src="images/SRA_screenshot_2.png">

The read accession numbers of the selected sequencing runs can be downloaded as a list. 

Activate the Conda environment (including the BioConda package `sra-tools`):

```
conda activate /projects/e32825/condaenvs/sratools_env
```

Get read files for one sequencing run:
```
prefetch SRR11192680
fasterq-dump SRR11192680
```

Get read sequences from a list of run IDs downloaded from SRA: 
```
prefetch --option-file /projects/e32825/data/SRR_Acc_List.txt
fasterq-dump SRR111*
```

---

# [Back to table of contents](Home)

---

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
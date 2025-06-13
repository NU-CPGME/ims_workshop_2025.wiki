**June, 2025**

_Egon A. Ozer, MD PhD_ (e-ozer@northwestern.edu)  
_Ramon Lorenzo-Redondo, Ph.D._ (ramon.lorenzo@northwestern.edu)

## Phylogenetic analyses

During this part of the workshop we are going to introduce basic concepts needed to perform phylogenetic analysis. We will run various steps to complete a single exercise that will help us understand the general steps needed to complete phylogenetic and phylodynamics analysis.


First, we need to activate the phylogenetics environment

**Activate environment with software:**
I previously created an environment with necessary software

```
conda activate /projects/e32825/condaenvs/phylogenetics_env
```

*If you want to create the environment later somewhere else:*
```
mamba create -c bioconda -n phylogenetics_env \
mafft \
iqtree \
treetime \
hyphy
```

Or install using the <i>**phylogenetics.yaml**</i> file from the GitHub site: [condaenvs](https://github.com/NU-CPGME/ims_workshop_2025/tree/main/condaenvs)


**Copy the lecture files and move to phylogenetics folder**
```
mkdir -p /projects/e32825/<your NetID>/phylogenetics

cp -r /projects/e32825/data/phylogenetics /projects/e32825/<your NetID>/phylogenetics

cd /projects/e32825/<your NetID>/phylogenetics

```

### Exercises


#### 1. Alignments

After understanding the basic concepts of Multiple Sequence Alignment, we are going to generate an alignment as a first step of our analysis. We will use all BA.4 SARS-CoV-2 full genome sequences that were publicly available by April 30th 2022 from [**GISAID**](https://gisaid.org/). We will use the SARS-CoV-2 reference genome to speed up the process.

```
mafft \
  --auto \
  --thread -1 \
  --keeplength \
  --addfragments SARSCoV2_BA4.fasta \
  CoV2RefSeq.fasta \
  > SARSCoV2_BA4.sequences_aligned.fasta
```

To compare well-resolved alignments with more difficult ones, we will also generate another alignment with a highly variable virus, HIV-1, using sequences dowloaded from the HIV sequence database [https://www.hiv.lanl.gov/content/index](https://www.hiv.lanl.gov/content/index). We will analyze the highly variable Envelope (receptor binding protein) gene.

**High variability alignment**

```
mafft \
  --auto \
  --thread -1 \
  HIV1_CON_2021_Simple_env_DNA.fasta \
  > HIV1_CON_2021_Simple_env_DNA_aligned.fasta
```

Visualize each alignment with https://www.ncbi.nlm.nih.gov/projects/msaviewer/ pasting the raw fasta file from github or later in your own computer dowloading software such as [SeaView](http://doua.prabi.fr/software/seaview)


#### 2. Tree building (ML Phylogenies)

Now that we have covered the theoretical background behind phylogenetic tree inference, we are going to practice using the ML method. We will analyze the intra-host evolution of HIV-1 using data from a study performed by Liao et a. (_Co-evolution of a broadly neutralizing HIV-1 antibody and founder virus. Nature 497(7446):469-76, 2013. doi:10.1038/nature12053 PMID 23552890._) 

```
iqtree2 -s IntraHostHIVenvLiao2013_NoStop_subalign.fasta -T AUTO -B 1000 -pre ./IntraHostHIVenvLiao2013_NoStop_subalign.fasta 
```

We will visualize the tree with the online tool https://icytree.org/ by pasting directly the file or later in your own computer dowloading software such as [FigTree](http://tree.bio.ed.ac.uk/software/figtree/) 


#### 3. Selection Analysis

To get exposed to selection analysis we will do a short exercise using Hyphy. We will use the previous alignment that was modified to be in-frame.

Use the Newick file: IntraHostHIVenvLiao2013_NoStop_subalign.fasta.treefile.nwk

```
hyphy meme --alignment IntraHostHIVenvLiao2013_NoStop_subalign.fasta --tree IntraHostHIVenvLiao2013_NoStop_subalign.fasta.treefile.nwk --output hyphy_meme_IntraHostHIVenvLiao2013_NoStop_subalign
```
We can visualize the results using http://vision.hyphy.org


Alternatively, we can use the Datamonkey server:

  1. Go to: http://www.datamonkey.org/

  2. Select Episodic Site Selction Analysis (MEME)

  3. Upload File: IntraHostHIVenvLiao2013_NoStop_subalign.fasta

  4. Check results and identify sites under positive selection. 

We will view the alignment using the **Highlighter** tool from the HIV sequence database from Los Alamos.

  1. Go to: https://www.hiv.lanl.gov/content/sequence/HIGHLIGHT/highlighter_top.html

  2. Upload File: IntraHostHIVenvLiao2013_NoStop_subalign.fasta




#### 4. Phylodynamics
Imagine that you are studying the molecular evolution of SARS-CoV-2. After a huge surge of SARS-CoV-2 cases during the winter of 2021-2022 due to the appearance of the SARS-CoV-2 Omicron lineages, reports indicate that new lineages of this variant are spreading. These lineages, BA.4 and BA.5, seem to be spreading rapidly and you want to analyze their characteristics, population dynamics, and geographical origin. We will use full genome sequences from all viruses designated as BA.4 through April 30th 2022 to study this lineage.

<img width="800" src="images/COVID_Headline.png">

We will apply simple concepts of coalescence and phylodynamics to analyze the origin of the BA.4 lineage of SARS-CoV-2. We will use the alignment generated in **Exercise 1**. We will use TreeTime to perform this analysis.

  1. Check the alignment and assess QC with **SeaView**

  2. Generate an ML tree as in **Exercise 2**
```
iqtree2 -s SARSCoV2_BA4_Aligned_NoRef.fasta -T AUTO -m GTR+F+R4 -alrt 1000 -pre ./SARSCoV2_BA4_Aligned_NoRef.fasta
```
  *This tree takes long to run so we can use the output already available for the next step, but you can run it later.*
  
  3. Use the output and metadata including dates to generate a temporal tree and coalescence analysis using ML approach.
  
```
treetime --confidence --relax 1.0 0.5 --aln SARSCoV2_BA4_Aligned_NoRef.fasta --tree SARSCoV2_BA4_Aligned_NoRef.fasta.treefile --dates SARSCoV2_BA4.metadata.tsv --coalescent skyline --clock-filter 4 --clock-rate 0.0008 --clock-std-dev 0.0004 --branch-length-mode marginal --outdir timetree_out
```


  4. Perform ML ancestral state reconstruction to analyze phylogeography.

```
treetime mugration --tree timetree_out/timetree.nexus --states SARSCoV2_BA4.metadata.tsv --attribute country --outdir mugration_out
```

We will visualize the tree and perform initial analysis with ggtree in R in the next **R-Basics module**

I recommend to check ggtree for better visualization options: https://yulab-smu.top/treedata-book/

**With this final visualization we can estimate the most likely origin and expansion pattern of BA.4.**

---

# [Back to table of contents](Home)


---
<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
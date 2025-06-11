**June 2025**

*Egon A. Ozer, MD PhD (<e-ozer@northwestern.edu>)*  
*Ramon Lorenzo Redondo, PhD (<ramon.lorenzo@northwestern.edu>)*  

---

[Quest User Guide](https://services.northwestern.edu/TDClient/30/Portal/KB/ArticleDet?ID=505)

Because Quest has so many users, it implements a job management system for balancing and prioritizing resources such as time, memory, and processors. The job management system used by Quest is Slurm.

When you log into Quest, you are in what is called a "login node". This is a limited resource environment that should be used only for submitting jobs or at most very small tasks. 

A few examples of what can be done from the login node:

* Building conda environments
* Installing software from source
* Uploading or downloading small amounts of data (not hundreds of sequence read files!)
* Small tasks requiring little memory, processors, or time 

The more resources you take from the login node, the harder it will be for anyone else logged into that node to do their work. And if it's egrigious enough, you could risk getting your Quest access limited or pulled by the administrators. Yikes!

The general guidance is that most regular analyses should be submitted as Slurm jobs. 

# Section 1 - Single job batch scripts

Batch scripts can be created in and edited in a simple text editor on your computer (don't use Word!) or a code editor like [Visual Studio Code](https://code.visualstudio.com/) which also has some nice syntax highlighting options. 

The easiest is probably to have a template in your home folder on Quest that you can edit in nano.

## Section 1.1 -  Batch script header

The first line of batch script should start with the bash shebang: `#!/bin/bash`

That should be followed by your job parameter requests as `#SBATCH` parameters.

1. These parameters are likely to be the same in all your jobs so they can stay at the top for easy editing. The actual order of the SBATCH parameters doesn't matter.

<i>**batch.sh**</i>

```Shell
#!/bin/bash
#SBATCH -A e32825
#SBATCH -p short
#SBATCH -N 1
```

`-A`: Allocation, which is the Quest genomics allocation that you should always be using for genomics jobs.

`-p`: partition to use. `short` is for jobs expected to require 4 hours of compute time or less. Other partitions and their available resources in terms of nodes, cores, and max job duration are found [here](https://www.it.northwestern.edu/departments/it-services-support/research/computing/quest/genomics-compute-cluster.html).

`-N`: Number of nodes requested. All of the software we use in this workshop can be multithreaded, but generally only run on a single computer (i.e. node) so this will almost always stay at 1. 

2. These parameters will be needed to be changed based on the memory, processory, and time requirements of your job. The more you request of any of these parameters, the longer it may take your job to start. But if the resources you request are too small, your job may fail or run out of time before finishing.  

<i>**batch.sh**</i>

```Shell
#SBATCH --ntasks-per-node=12
#SBATCH -t 04:00:00
```

`--ntasks-per-node`: The total number of processors, i.e. cores or threads, that you are requesting access to. Different job partitions (see above) have different numbers of processors per node available, so don't request too much. 

`-t`: Amount of time requested in the format HH:MM:SS. Partitions have different time maxima. See above.

You can also request certain amounts of memory using `--mem` or `--mem-per-cpu`, but if you leave this setting out, the default is 3.25 GB per core requested. So if you request 12 cores, as above, then you are automatically requesting 39 GB of memory for your job. The default is often sufficient, but you may have to adjust based on your analysis' needs. 

3. Finally, you should include some information about outputs and error messaging

<i>**batch.sh**</i>

```Shell
#SBATCH --job-name=myjob
#SBATCH -o myjob.out
#SBATCH -e myjob.err
#SBATCH --mail-user=abc@northwestern.edu
#SBATCH --mail-type=FAIL
```

`--job-name`: Identifies your job in `squeue`.

`-o`: Name of the file that captures the STDOUT output of your job's commands.

`-e`: Name of the file that captures the STDERR output of your job's commands.

`--mail-user`: Your email address

`--mail-type`: The conditions in which the server will email. This can be BEGIN, END, FAIL, ALL, or some combination of these separated by commas. Unless you like getting lots of emails from Slurm, either excluding this or just using FAIL should be sufficient. 

## Section 1.2 - Batch script commands

Underneath the shebang and the SBATCH parameters you put all of the commands you want to run in your job. This can be any combination of bash commands including loops or conditionals. 

#### Example batch script:

<i>**batch.sh**</i>

```Shell
#!/bin/bash
#SBATCH --job-name="trim_reads"
#SBATCH -A e32825
#SBATCH -p short
#SBATCH -t 00:05:00
#SBATCH -N 1
#SBATCH --ntasks-per-node=12
#SBATCH -o trim_reads.out
#SBATCH -e trim_reads.err
#SBATCH --mail-user=abc@northwestern.edu
#SBATCH --mail-type=FAIL

cd ~
mkdir -p IMS_ws
cd IMS_ws

# Trim reads
/projects/e32825/Applications/fastp \
    --in1 /projects/e32825/data/bacteria_assembly/workshop_reads/GAS_1.fastq.gz \
    --in2 /projects/e32825/data/bacteria_assembly/workshop_reads/GAS_2.fastq.gz \
    --out1 GAS_trimmed_paired_1.fastq.gz \
    --unpaired1 GAS_trimmed_unpaired_1.fastq.gz \
    --out2 GAS_trimmed_paired_2.fastq.gz \
    --unpaired2 GAS_trimmed_unpaired_2.fastq.gz \
    -h GAS_fastp.html -j GAS_fastp.json \
    -w 12
```


# Section 2 - Submitting Slurm jobs

Easy: `sbatch batch.sh`

# Section 3 -  Monitoring Slurm jobs

You can see whether you job is pending or running using the following command:

```Shell
squeue --me
```

# Section 4 - Array batch scripts:

One of the superpowers of a compute cluster like Quest is that, if resources allow, you can run lots of jobs at the same time unlike on your own computer where you often have to run them one after the other. For example, if you have just sequenced 50 genomes on the MiSeq, rather than assemble them one at a time on your computer you can instead assemble them all at the same time in Quest.

Array jobs allow you to easily run the same commands on a set of data. 

Array job scripts are formatted very similar to single job scripts with a few additions:

## Section 4.1 - Array batch header

You should have all the same parameters as above, but now you'll have to include an SBATCH parameter that tells Slurm to start multiple jobs from the same script submission:

<i>**array_batch.sh**</i>

```Shell
#SBATCH --array=0-2
#SBATCH -o myjob.%A_%a.out
#SBATCH -e myjob.%A_%a.err
```

`--array` This tells Slurm how many jobs to start from this script. This is a zero-based count so in this example you have four different data inputs and want to start 3 jobs: 0, 1, and 2. 

You should also change the STDOUT `-o` and STDERR `-e` output files to include the job number assigned by Slurm (`%A`) and the array number of the job (`%a`), i.e. 0, 1, or 2. This way the output files from the job won't all have the same name and overwrite each other.

## Section 4.2 - Array batch commands

Here is where we tell the job what the parameters are for each job submitted from this script. One easy way to do this is to have those parameters in a separate text file. For example, if you have multiple sequence read files and you want to run the same commands on each, then you should have a separate file that will contain the prefixes of all those read files, one per line:

<i>**list.txt**</i>

```
ws_a
ws_b
ws_c
```

In this case, these are the prefixes of `ws_a_1.fastq.gz`, `ws_a_2.fastq.gz `, `ws_b_1.fastq.gz`, etc.

Then in your batch script you will want to read these parameters in one at a time based on the array number the job is currently submitting. Here is what those commands in your script should look like:

<i>**array_batch.sh**</i>

```Shell
IFS=$'\n' read -d '' -r -a input_args < list.txt
library=${input_args[$SLURM_ARRAY_TASK_ID]}
```

Without going into too much detail, each time an array job is submitted from the main batch script, it reads the *list.txt* file in, then assigns the variable at the position in the list correspnding to the array number, i.e. if it's the first array job (0), then it will pick the first value in the list (ws_a) and assign it to a variable called "library". 

After this you can have similar bash commands, but now instead of having just one fixed read set name, you will want to substitute the inputs and outputs with the variable name "library" like so: `${library}`

#### Example array batch script:

<i>**array_batch.sh**</i>

```Shell
#!/bin/bash
#SBATCH --job-name="trim_reads"
#SBATCH -A e32825
#SBATCH -p short
#SBATCH -t 00:05:00
#SBATCH -N 1
#SBATCH --ntasks-per-node=12
#SBATCH --array=0-2
#SBATCH -o trim_reads.%A_%a.out
#SBATCH -e trim_reads.%A_%a.err
#SBATCH --mail-user=abc@northwestern.edu
#SBATCH --mail-type=FAIL

IFS=$'\n' read -d '' -r -a input_args < list.txt
library=${input_args[$SLURM_ARRAY_TASK_ID]}

cd ~
mkdir -p IMS_ws
cd IMS_ws

# Trim reads
/projects/e32825/Applications/fastp \
    --in1 /projects/e32825/data/bacteria_assembly/workshop_reads/batch/${library}_1.fastq.gz \
    --in2 /projects/e32825/data/bacteria_assembly/workshop_reads/batch/${library}_2.fastq.gz \
    --out1 ${library}_trimmed_paired_1.fastq.gz \
    --unpaired1 ${library}_trimmed_unpaired_1.fastq.gz \
    --out2 ${library}_trimmed_paired_2.fastq.gz \
    --unpaired2 ${library}_trimmed_unpaired_2.fastq.gz \
    -h ${library}_fastp.html -j ${library}_fastp.json \
    -w 12
```

<i>**list.txt**</i>

```
ws_a
ws_b
ws_c
```

## Section 4.3 - Using multiple parameters in an array job

Time to get a bit fancier.

Let's say you have multiple read files and want to align them against different reference sequences. To do this, add the second parameter, i.e. the reference sequence file name, to the *list.txt* file separated from the first parameter by a tab:

<i>**list.txt**</i>

```
ws_a    PAO1.fasta
ws_b    PAO1.fasta
ws_c    PA14.fasta
```

Then in your batch script change the commands that read the list.txt into variables as below to read in multiple variables per line:

<i>**array_batch.sh**</i>

```Shell
readarray -t list < list.txt
read -r -a vars <<< ${list[$SLURM_ARRAY_TASK_ID]}

library=${vars[0]}
reference=${vars[1]}
```

Now you can use the `${library}` and `${reference}` variables as needed in your subsequent commands.

# Section 5 - Conda and Slurm

If you want to use a Conda enviroment within a batch job script, you'll have to add the following line to the script before the `conda activate` line:

```Shell
eval "$(conda shell.bash hook)"
```

After that you can activate the conda environment in the script as usual. 

```
conda activate /projects/e32825/condaenvs/alignment_env
```

# Section 6 - Optional functions

Here are a few small functions I have found useful when using Quest. Add these to your `~/.bashrc` file on Quest. Log out and back in again after changing the `.bashrc` file or use the commmand `source ~/.bashrc` to implement the changes. 

## Section 6.1 - `my_squeue`

This function provides more information from the squeue command on Quest:

```Shell
alias my_squeue='squeue --format="%.18i %.9P %.30j %.8u %.8T %.10M %.9l %.6D %R" --me'
```

## Section 6.2 - `pretty_tsv`

This function allows you to view tab-separated data files (.tsv) in the terminal in evenly-spaced columns. 

```Shell
function pretty_tsv {
    column -t -s $'\t' "$@"
}
```

After running the command `source ~/.bashrc` compare the outputs of the following commands:

```Shell
cat /projects/e32825/data/examples/example.tsv
```

```Shell
pretty_tsv /projects/e32825/data/examples/example.tsv
```

If you want a similar function for comma-separated (.csv) files, you can make a new function named pretty_csv and change the tab character`\t` to a comma `,`.

---

# [Back to table of contents](Home)

---

<a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/"><img alt="Creative Commons License" style="border-width:0" src="https://i.creativecommons.org/l/by-sa/4.0/88x31.png" /></a><br />This work is licensed under a <a rel="license" href="http://creativecommons.org/licenses/by-sa/4.0/">Creative Commons Attribution-ShareAlike 4.0 International License</a>.
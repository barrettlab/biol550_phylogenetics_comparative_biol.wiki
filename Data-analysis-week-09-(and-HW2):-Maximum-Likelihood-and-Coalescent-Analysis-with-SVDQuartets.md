

# How do I log into a remote server?

```bash
ssh [my_username]@server.name

# For example, if you user name was cornelius, you would type:

ssh cornelius@myco.bio.wvu.edu
# then enter your case-sensitive password. You get three tries. After that, you are automatically blacklisted! 
```

# OK, I'm logged in -- now what?


```bash
# Where am I? (Present Working Directory)

pwd

# How do I get to my folder (really my DIRECTORY)?
# This command (cd) tells me to change directory, first go to the root directory (/), then to 'data', then to 'Biol550_2022', then to my directory

cd /data/Biol550_2022/craig

# Where am I?

pwd

# Whats in this directory?

ls

# I don't see anything (because there is nothing there yet)

# lets move some data from 'datasets' to where I am (my present working directory)
# Below: cp = 'copy'	../ = 'go up one level and into datasets'		*.fasta = a wildcard that corresponds to all files ending in '.fasta'

cp ../datasets/*.fastq .

# Now whats in this directory?

ls

# Okay now I see stuff, but I want more information like file sizes, dates generated, etc.

ls -lh

# OK, cool. Now I'm ready to start doing stuff.
```

# Maximum likelihood analysis with IQtree2

You'll find three alignments in your directory:

1. atp1.fasta
2. atp6.fasta
3. concatenated_atp1_atp6.fasta

These are two plant mitochondrial genes that have already been aligned. Because they are mitochondrial (haploid) loci, they are linked as a single locus, so we can concatenate them.

In other words, they should follow the same history, unlike e.g. two unlinked nuclear loci on different chromosomes.

## Let's build some trees with IQtree 2. 

We will build trees for atp1, atp6, and then the concatenated alignment.

Here are some links:

[IQtree2 website](http://www.iqtree.org/)

[IQtree2 paper, Minh et al., 2020](https://academic.oup.com/mbe/article/37/5/1530/5721363)

[IQtree documentation -- it does a LOT!](http://www.iqtree.org/doc/)

## Build a tree for atp1

```bash
iqtree -s atp1.fasta -m MFP -bb 100

# where:
# -s = your input data
# -m = your best fit substitution model
# -m MFP tells IQtree to fit a bunch of different models to your data ald select the best one
# -bb 100 = do 100 ultrafast bootstraps and place them on the ML tree
```

## Build a tree for atp6

```bash
iqtree -s atp6.fasta -m MFP -bb 100
```

## Build a tree for the concatenated data

```bash
iqtree -s atp6.fasta -m MFP -bb 100
```

































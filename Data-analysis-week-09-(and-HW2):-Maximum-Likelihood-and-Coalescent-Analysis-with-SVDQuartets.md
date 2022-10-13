# Before getting started, download a terminal application (windows users)

[Windows: MobaXterm](https://mobaxterm.mobatek.net/)

Mac users, just open your 'terminal' application

[Both mac and windows, you can also install filezilla to drag/drop files](https://filezilla-project.org/)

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
# Below: cp = 'copy'	../ = 'go up one level and into datasets'		*.fasta, *.nex = a wildcard that corresponds to all files ending in '.fasta' or '.nex'

cp ../datasets/*.fastq .
cp ../datasets/*.nex
# Now whats in this directory?

ls

# Okay now I see stuff, but I want more information like file sizes, dates generated, etc.

ls -lh

# OK, cool. Now I'm ready to start doing stuff.
```

# Part 1. Maximum likelihood analysis with IQtree2

You'll find three alignments in your directory:

1. atp1.fasta
2. atp6.fasta
3. concatenated_atp1_atp6.fasta

These are two plant mitochondrial genes that have already been aligned, across members of the order Poales, which contains grasses, sedges, rushes, and many other families. Because they are mitochondrial (haploid) loci, they are linked as a single locus, so we can concatenate them.

In other words, they should follow the same history, unlike e.g. two unlinked nuclear loci on different chromosomes.

## Let's build some trees with IQtree 2. 

We will build trees for atp1, atp6, and then the concatenated alignment.

Here are some links:

[IQtree2 website](http://www.iqtree.org/)

[IQtree2 paper, Minh et al., 2020](https://academic.oup.com/mbe/article/37/5/1530/5721363)

[IQtree documentation -- it does a LOT!](http://www.iqtree.org/doc/)

## Build a tree for atp1

```bash
iqtree2 -s atp1.fasta -m MFP -bb 1000 -nt 4

# where:
# -s = your input data
# -m = your best fit substitution model
# -m MFP tells IQtree to fit a bunch of different models to your data ald select the best one
# -bb 1000 = do 1000 ultrafast bootstraps and place them on the ML tree
# -nt 4 = use 4 parallel threads (out of 32 possible on myco) to speed things up
```

## Build a tree for atp6

```bash
iqtree2 -s atp6.fasta -m MFP -bb 1000 -nt 4
```

## Build a tree for the concatenated data

```bash
iqtree2 -s concatenated_atp1_atp6.fasta -m MFP -bb 1000 -nt 4
```

# After generating your trees, you will see a bunch of output.

Three files ending in '.contree' are your bootstrap consensus trees. Pull these off of the server (drag/drop)

You can open and edit these in FigTree. Select "Phoenix dactylifera" and reroot (outgroup).

The files ending in 'iqtree' contain all the info from your analyses. Grab these as well.

# Part 2. Coalescent analysis with SVDQuartets

Now, let's analyze the other (fourth) dataset, Dataset_S4_ISSRseq_SNPs.nex

This is a dataset composed of nuclear SNPs (single nucleotide polymorphisms) for four putative species of heterotrophic orchid in the Corallorhiza striata species complex. The dataset is not an alignment per se, but a file of all variant positions that were sequenced with a new method we published last year

[ISSRseq, Sinn, Simon et al., 2022, Methods in Ecol & Evol](https://besjournals.onlinelibrary.wiley.com/doi/abs/10.1111/2041-210X.13784)

[Corallorhiza striata](https://goorchids.northamericanorchidcenter.org/species/corallorhiza/striata/)

# OK, let's begin

## start paup

```bash
paup4a168_ubuntu64
```

## read in a dataset, e.g.

```bash
execute Dataset_S4_ISSRseq_SNPs.nex
```

```bash
## Run svdquartets with 500 std bootstraps, coalescent model (default), sampling all quartets
svdq evalQuartets=all bootstrap=standard nreps=100 nthreads=10 treefile=striata_coalescent.tre;

# This may run for about 20-30 minutes!
```

```bash
## Now run svdquartets with 500 std bootstraps, with the 'concatenation' model, sampling all quartets
## This model treats the entire dataset as a single locus (e.g. all linked)
svdq evalQuartets=all bootstrap=standard nreps=500 nthreads=28 treefile=striata_concatenated.tre;
```

```bash
## Now, read in the trees you just calculated (may need to specify maxtrees limit, say, 10000)
execute striata_coalescent.tre;

## Compute 50% majority rule consensus of trees
contree all/strict=no majrule=yes usetreewts=yes treefile=bootMajRule_10.tre;

## Repeat the previous 2 steps for the concatenated tree analysis, but change the output name

## Now you can edit the trees in Geneious or FigTree. You can select the node leading to all 'CA' accessions and reroot.
```

# Part 3. Homework 2 Questions.

1. Include all five of your trees, labeled. (There should be atp1, atp6, concatenated atp1 & 6, svdq coalescent tree, and svd concatenated tree). Make sure you present each as a phylogram if possible, and display bootstrap values.

2. ML: What is the best fit model for each tree (atp1, atp6, concatenated)? How do you know and what criterion does IQtree use to determine this?

3. ML: How do branch support and branch lengths vary between the trees for atp1 and atp6? What do you predict the effect will be on both in the analysis based on concatenated data? How do these metric compare among the concatenated and single-locus data?

4. Can you see any conflicting relationships between the 2 atp single locus trees? Are these conflict supported? How are they "resolved" in the concatenated tree? How does branch support change in the concatenated tree compared to each single-locus tree?

5. svdquartets: How do support values differ among the coalescent (each locus independent, unlinked) and concatenation (single-locus) svdq trees?

6. svdquartets: Which would you expect to have higher boostrap support, generally speaking, and why?

7. svdquartets: Which of the two would you generally place more confidence in, given what you know about the dataset, and why?



































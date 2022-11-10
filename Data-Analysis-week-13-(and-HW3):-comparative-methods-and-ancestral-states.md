### Homework 3: Ancestral state reconstruction and comparative methods. We will use the genus [Hexalectris](http://www.theplantlist.org/browse/A/Orchidaceae/Hexalectris/) as a case study for ancestral state reconstruction. This is a leafless orchid genus found across North America (southern US and Mexico). This genus has now been placed in another, larger, closely related genus (Bletia), but in my opinion this is not well justified, so we will continue to call it Hexalectris. Some [photos](https://swbiodiversity.org/seinet/taxa/index.php?taxon=Hexalectris) and specimens. We are going to code the transition to obligate parasitism and loss of photosynthesis as both discrete characters based on the pseudogenization and loss of genes in the plastid genome as well as use a composite, continuous character of the degree of plastid genome degradation due to relaxed selective pressures and gene functional loss. See our [paper](https://academic.oup.com/mbe/article/36/9/1884/5486068) from a few years ago.


# Load libraries in RStudio
### if library is not installed, then use e.g.  install.packages("picante")

```bash
library(ape)
library(phytools)
library(geiger)
library(picante)
```

## Files needed:

[Tree](https://github.com/barrettlab/biol550_phylogenetics_comparative_biol/files/9982715/01_ultrametric.txt)

[data](https://github.com/barrettlab/biol550_phylogenetics_comparative_biol/files/9982713/genes.csv)

# read tree as newick
```bash
tre<-read.tree("01_ultrametric.txt")

# plot tree
plot(tre)
```

# 1. Check if you tree is binary (no polytomies), rooted, and ultrametric (all required for ASR)

```bash
is.binary(tre)
is.rooted(tre)
is.ultrametric(tre)
```

# 2. Read data as .csv ### need to be in same row order as tree!

```bash
dat<-read.csv("genes.csv",header=TRUE)

## In your data folder, open the .csv file in MS excel and have a look at it. What are the data? How are they coded?
```


# 3. Check data


```bash
dat
```

# 4. Set rows to be the species names, in 1st column of data file

```bash
rownames(dat)<-dat$Species
```

# 5. Reorder the data rows to match the order of tree tips.  CRUCIAL!!!

```bash
dat<-dat[match(tre$tip.label,rownames(dat)),]
```

# 6. Continuous characters: Create a vector of evidence for photosynthetic loss. Here, a functional gene = 0, a pseudogene = 1, and a gene loss = 2

```bash
sum2 <- dat$sum2
```

# 7. give row names to the vector you created

```bash
names(sum2) <- rownames(dat)
```

# 8. Fit a model of continuous character evolution under Brownian Motion, then have a look at the estimates for ancestral states

```bash
fit<-fastAnc(tre,sum2,vars=TRUE,CI=TRUE)
print(fit,printlen=10)
```

# 9. Now, plot the ancestral states on the tree. This will create a "rainbow tree"

```bash
obj<-contMap(tre2,sum2,plot=TRUE)


# Under 'export' you can save the file as a pdf or as other formats. Save the output.
```


# 10a. Discrete characters: We have plotted ancestral states of a continuous character, but now let's explore discrete characters.
## We will first have a look at ndhA. Here is the function of that gene: [ndhA](https://www.uniprot.org/uniprotkb/Q37165/entry)

```bash
ndhA<-dat$ndhA  # creates a vector of discrete characters for ndhA functionality (intact/pseudogene/lost)
# optional - check the data to verify correct order
ndhA
```

# 10b. Set a model in which only changes from 0-->1 or 0-->2 ar allowed, each at cost = 1

## This will create a 3x3 cost state change matrix, allowing no reversals

```bash
trans<-matrix(c(0,0,0,1,0,0,1,1,0),nrow=3)

## check the transition rate model (optional)
trans
```

# 10c. Use the 'ace' function to reconstruct discrete ancestral states for ndhA

```bash
ndhArec<-ace(ndhA,tre,type="discrete",model=trans)
```

# 11. specify colors for each character state

```bash
cols <- c("green","blue","red")
```

# 12. plot tip labels as circles

```bash
plot(tre)
tiplabels(pie=to.matrix(ndhA,sort(unique(ndhA))),piecol=cols,cex=0.3)
```

# 13. finally, plot ancestral values at nodes as pie charts

```bash
nodelabels(node=1:tre$Nnode+Ntip(tre), pie=ndhArec$lik.anc,piecol=cols,cex=0.5)

# Under 'export' you can save the file as a pdf or as other formats. Save the output.
```

# 14. Now, repeat the process for three other genes (repeat steps 10-13): atpA, rpl16, and psbA, with different functions

## atpA, a subunit of the chloroplast thylakoid ATP synthase, which helps maintain a proton gradient across the thylakoid membrane

## [atpA](https://www.uniprot.org/uniprotkb/P56757/entry)

## rpl16, a ribosomal protein subunit, e.g. a "housekeeping" gene not directly involved in photosynthesis

## [rpl16](https://www.uniprot.org/uniprotkb/P56793/entry)

## psbA, a gene encoding subunit 1 of Photosystem II, which is directly involved in photosynthesis

## [psbA](https://www.uniprot.org/uniprotkb/P48183/entry)

# 15. HW3 Questions

## Continuous traits

1. We made up a quick and dirty "composite" trait to quantify the evidence of photosynthetic loss in Hexalectris (explained above). Which taxa show the most/least evidence of photosynthetic degradation overall, in terms of gene losses/pseudogenes? Include the figure you produced.

2. Starting from the root of the tree, we have a leafy, autotrophic species (Bletia roezlii), then a reduced-leaf, heavily mycotrophic species, Basiphyllaea corallicola. How would you describe the process of plastid genome evolution from the "rainbow tree" figure you generated, starting from the root, and working your way through the tree to the tips?

## Discrete traits

3. What is the effect of photosynthetic loss on the fates of the four genes for which you reconstructed ancestral states, given what you know about each gene (see links)? Include the figures you produce.

4. How much certainty is there in general in the reconstruction of ancestral states for each gene (look at the pie charts)? What happens as you move deeper into the tree, and why do you think that is?

5. Let's say you conducted field measurements of photosynthesis rates for each species (sampling ten individuals of each species), and you wanted to compare gene functional status for psbA with these photosynthetic rate data. What method would you choose, given that you are making comparisons between different species as data points? (See lecture on comparative methods for a review, comparing a discrete and continuous trait). What would you expect the relationships to be between the two traits?



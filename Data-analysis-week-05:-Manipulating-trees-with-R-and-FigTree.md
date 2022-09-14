# Manipulating phylogenetic trees in R -- Week 05		

## Biol 550 Phylogenetics and Comparative Biology
The objective of this exercise is to familiarize you with the structure of phylogenetic trees, and to give you a bit of practice with the program R.  I strongly suggest saving your code in RStudio, or copy/pasting into a text file and saving your bits of code that worked!

1. **Download R**: https://www.r-project.org/ 
2. **Download and install RStudio**: https://www.rstudio.com/products/rstudio/download/

- Set up a folder (on your desktop, or somewhere easy to access) as your working directory.  
- Navigate to this directory (Session > set working directory; OR, setwd(path/to/my/directory)
- Important R skill: install a package from CRAN, the Comprehensive R Archive Network
```bash
install.packages("package_name")   ### You need the double quotes here!!!
e.g. install.packages("phytools")
```

- Another important skill: loading libraries

```bash
library(package_name)   ### quotes here are optional
e.g. library(phytools)
```



3. **Download FigTree**: https://github.com/rambaut/figtree/releases 

4. **Manipulating trees in R** -- Follow tutorial in phytools package (written by Liam J. Revell):
http://www.phytools.org/eqg/Exercise_3.2/

4. **Manipulating trees with Figtree**: 
- download the following tree, which contains nuclear DNA for palms in the genus Brahea
- [05_all_nrDNA_Brahea.txt](https://github.com/barrettlab/biol550_phylogenetics_comparative_biol/files/9569522/05_all_nrDNA_Brahea.txt)
- Brahea armata (Arroyo Grande, Baja California, Mexico)

![726px-BraheaArroyoGrande](https://user-images.githubusercontent.com/35808703/190249874-50a6280c-1ca0-4200-9061-8c6ee569137e.png)

- Open the tree file with a text editor. What do you see?

- Now, open with FigTree.

- Root the tree.

- Select and color some branches.

- Display the bootstrap values. In the original tree text file, how is this information displayed?

- Play around with the font sizes and types for the node/branch support values and the terminal taxon names.

- Save your tree as a pdf.

## 5. Challenge for Week 5 (not actually due, just see if you can do it!):
Using R, recreate this tree exactly as you see it, or as close as you can get to it.  You are free to use any resources necessary, but be sure to save your R-code!  Also, save your tree file.


![bearfish_tree](https://user-images.githubusercontent.com/35808703/190250482-10ac2c8e-c762-4021-a808-679f52a5f775.png)

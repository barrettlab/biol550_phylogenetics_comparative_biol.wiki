## Premise
1. Today's activity will focus on coding organismal features as characters and character states.
2. You will be given an image set of __14 species of fish__, which you will use to code at least __10 characters__ that vary among them.
3. You will __code the characters__, then enter the character states into a specific file format, for analysis with TNT, a program that conducts Parsimony analysis.
4. Then, you will make a tree figure, with the images of the fish pasted on, and interpret the figure.
5. Lastly, we will answer a set of __questions__, (1-3).
6. __*Provide your answers (including character state definitions, your data matrix, tree images, and written answers) as a word doc, ppt presentation, or pdf.*__

## Materials/software needed:

*Before you start: create a folder on your desktop, or somewhere else, called __Biol550_analysis__*. You can keep all data, files, output/results, and software here, unless you have a more organized approach (which I would encourage!).

1. A decent text editor. I suggest [Notepad++](https://notepad-plus-plus.org/downloads/) for windows users and [BBedit](https://www.barebones.com/products/bbedit/) for mac users.
2. [The fish](https://github.com/barrettlab/biol550_phylogenetics_comparative_biol/files/9311977/Fish_character_coding.pptx)
3. [A template .tnt file](https://github.com/barrettlab/biol550_phylogenetics_comparative_biol/files/9310658/example_morph.txt), where you will enter your formatted data matrix
4. MS excel (or you can build you matrix in a text editor, but excel is easier)
5. [Download TNT](http://www.lillo.org.ar/phylogeny/tnt/) and install it in your Biol550_analysis folder

## Procedure
1. Choose your __Outgroup__ species. This may take some time to think about, as you choose your characters. Basically, the outgroup species should be the one most distant to all of the other species, and at least for this exercise, should mainly represent primitive, or plesiomorphic, character states. One way to do this, for example, is to choose a genus outside of your genus of interest, or to choose the species with the most zeroes for character states (this gets much more complicated in actual research).
2. Define at least __ten characters and their states__ (code as 0/1/2. etc.), e.g.:
```bash
1. Body length:width ratio
   0 - less than 2
   1 - more than 2

2. Eye color
   0 - black
   1 - green/yellow/red
```
3. When you finish choosing your characters and defining their states, create a matrix of taxa x characters (excel makes this easy); a hypothetical example:
```bash
Species_A     000101111
Species_B     001110111
Species_C     001101111
Outgroup      010000000
```
### Here is an example of my character coding (feel free to use the same name codes for the fish):
```bash
LmBass	11101100211
NoPike	1000?000201
WhPerch	11101110211
YeBullh	01010011101
BlBass	11101100111
AlGar	0000?000001
ChCatf	01010011201
BrBullh	01010011101
SpDogf	11?10010000
StBass	11100100201
Musky	1000?000201
YePerch	11100100211
GrPick	1000?000201
RoBass	11101100211
```
### What do you think the '?' means? 

These are non-applicable character states, which are equivalent to missing data. For example, if 'Color of Anal Fin' is a character with states 0 = white and 1 = black, and some species lack an anal fin, just use '?' for that character state and those species.


4. Once your matrix is complete, you can copy/paste into a text file (the template TNT file from the link above). Find/replace tab characters ('\t') with nothing, and make sure there is a tab or spaces between the taxon names but not between the character states, as above.
5. Now, change the first number in the header of the TNT file to the number of characters you define (so 11 from above), leave a space, and then change the second number to the number of taxa (14, from the example above). Otherwise, TNT will yell at you when you try to load the data file. __Save your file__.

### The data file, in TNT format, should look like this:
```bash
xread 'example morphology'

LmBass	11101100211
NoPike	1000?000201
WhPerch	11101110211
YeBullh	01010011101
BlBass	11101100111
AlGar	0000?000001
ChCatf	01010011201
BrBullh	01010011101
SpDogf	11?10010000
StBass	11100100201
Musky	1000?000201
YePerch	11100100211
GrPick	1000?000201
RoBass	11101100211

p/;

;proc/;
```

6. __Loading your data__. Open TNT, then choose 'File > Open input file.' Choose your data file. It should execute without errors; let me know if you get any error messages (almost always a formatting issue with the data file).
7. __Choosing an outgroup__. From the 'Data' dropdown, choose 'Outgroup' and then select your preferred outgroup taxon.
8. __A basic tree search with random addition sequences (RAS) and tree bisection-reconnection branch swapping (TBR)__. Now, conduct a heuristic search: 'Analyze > Traditional search.' In the box that opens, set 'repls. (number of add. seqs.)' to 100. Choose under 'Swapping algorithm > TBR'. Now, press search. 
9. __Congrats, you just constructed your first parsimony tree!__. 



# QUESTION 1

## Here and following: please include images of your trees in your answers. If you want to be really fancy, you can copy the images from the fish ppt slide and paste at the tree tips, but this isn't necessary.

*A. How many trees did you recover, and what does it mean if you had >1 tree?*

*B. What is/are the length(s) of your shortest tree(s)? What does tree length represent?*

*C. Based on what you know about these different species of fish, does your tree make sense? Why/why not?* 



10. Now, choose 'Optimize > Synapomorphies > Map Synapomorphies'. You should see a tree or trees with numbers at the branches. These are how the characters were optimized on the tree based on Parsimony. To save, press 'm' and save as an .emf file (extended metafile). You can drag this file into an open word document or better yet, powerpoint. Right click and select 'edit picture' which will let you manipulate the file.



# QUESTION 2

*A. Which character states were synapomorphies for which branches? Do these make sense, given how you coded them? Why/why not?*

*B. Are there any characters that show up on multiple branches? What do we call these instances (from lecture), and how would you explain them?*

*C. How might you improve or expand upon your coding (i.e. number of characters, method for coding character states, etc.) to improve resolution of your tree?*

11. __Branch Support Values__ Now, click the paintbrush icon at top to clear all trees. Choose 'Analyze > Resampling' and then choose the 'Bootstrap' button. Click 'Absolute frequency' and unclick 'Frequency differences (GC)'. Set the number of replicates to 1000 and press ok. Save the tree as before and stick into a doc or ppt. __Repeat__ the analysis, instead, only with 'Frequency differences (GC)' checked but not 'Absolute frequency.' Save as above, so you can compare the two trees.

12. __Assessing character conflict__ As we will learn in lecture, bootstrapping is a way of quantifying confidence in branches across the tree. Higher values (close to 100) mean higher branch support, and more confidence in a particular clade in the tree. Basically, this is the __Absolute frequency__ of a clade among 1000 resampled trees. This tells us a lot, but does not tell us much about conflict among characters for certain branches. __Frequency difference (GC)__, however, does tell us a bit more. This tells us about the "difference between the frequency with which a given group is retrieved among the bootstrap replicates and the __most frequent contradictory group__," thus giving a different (i.e.'conflict-aware') account of resampling support compared with absolute frequencies.

# QUESTION 3

*A. What does branch support look like overall in your tree, and which branches received the highest support? Why, based on your character coding, do you think this is the case?*

*B. Compare your boostrap trees: are there branches that received high support for absolute frequencies? How do the GC frequencies for the branches compare? Are GC support values generally higher or lower than absolute support and why?*

*C. For branches where there is a difference between Abs/GC support, how does this relate to the tree in which you mapped synapomorphies? Can you see any correlations between the mapped synapomorphies and Abs/GC discrepancies? Why do you think that is the case (hint, the term 'conflict' should be appropriate here, potentially)?*



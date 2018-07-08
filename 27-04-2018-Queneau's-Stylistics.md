# Queneau's Stylistics

### Data

This experiment uses some of the code discussed in http://digitalhumanities.org/dhq/vol/1/1/000005/000005.html

### Methodology

The paper gives screen shots of code and provides links to web services allowing them to be run. There is not code provided by the paper. 

Having read the paper, I used the suggested Meville text against the web service to explore the output. 

Taking the text, I implemented the given algorithm using Python and the NLTK and string libraries. NLTK allows me to search for the relevant parts of speech and provides implementations of the taggers. The string library provides a built in function to mark up punctuation using Python itself instead of re-implementing the code. 

Using this, I was able to re-implement the code to create the reading according to its rules [formatives (F), signifiers (S) and bi-words (B)].

### Discussion

It appears that the Queneau's aim was to build an index of the author's style (an early stylometry?). Mark Wolff mentions that "his matrix analysis can be combined with the use of Markov chains in order to measure the authorship of texts" (DHQ, para 8). From this, one might see it as an early set of combinatorics, building from the Oulipean sense of potential. 


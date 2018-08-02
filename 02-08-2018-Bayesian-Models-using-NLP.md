#  Natural Language Processing (BookNLP)

### Data

In the initial run, I used the options in the example to get a known result and output. 

### Methodology
Clone the Book NLP project from: https://github.com/dbamman/book-nlp

Download the StanfordNLP from the link: http://nlp.stanford.edu/software/stanford-corenlp-full-2017-06-09.zip

If using Java 9 or above, the --add-modules java.se.ee flag must be added to the runjava file. Otherwise, I got a Java stack trace regarding a Reflection error. It appears that Java 9 is removing the java.ee interfaces. 
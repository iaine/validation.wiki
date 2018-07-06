# PCA Analysis

### Data

Initially I used the MFW/GenreWordData.txt. However, the Docuscope folder has the correct data. Look at the filenames. I used the data for 6.1 (Docuscope/Group1WholeNovelsDocuscopeClusterFigure6.1.txt)

### Method

Same assumption that R is used. No method is given in the paper. 

Read the R documentation on PCA and Stack overflow to create the R script. 

Initial options in  `ggplot(PCi,aes(x=PC1,y=PC2))` has no colours. 

Added these to see `ggplot(PCi,aes(x=PC1,y=PC2, col = Words))`  adds colours to the words to make it easier to read. This was to hardest one to reproduce and showed the issues for the reproducing work. 

### Discussion

The graph might be improved by changing hard-coded filenames to allow for scripting. 
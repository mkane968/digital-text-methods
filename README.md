# "A Computational Investigation of Literary Modernism" Repository Branch

The purpose of this research project is to investigate whether computational literary analysis methods can reveal a consistency within a corpus that aligns with an established literary era. I created a corpus based on Alison Parish's "A Gutenberg Poetry Corpus":

https://github.com/aparrish/gutenberg-poetry-corpus   

I filtered this corpus for authors born after 1875 to create a broad collection of modernist-era poetry. I cleaned the phrase "All Rights Reserved" from this corpus, removed some coauthored titles to avoid confusion of author values, and cut out 6 titles inappropriate for my analysis:
- 7928, Elizabeth Atkins,	"The Poet's Poet: essays on the character and mission of the poet as interpreted in English verse of the last one hundred and fifty years"
-	10140, Donald Lemen Clark, "Rhetoric and Poetry in the Renaissance\A Study of Rhetorical Terms in English Renaissance Literary Criticism"
- 19871, Nikolai Velimirović,	"Serbia in Light and Darkness\With Preface by the Archbishop of Canterbury, (1916)"
-	24815, Edward Ziegler Davis, "Translations of German Poetry in American Magazines 1741-1810"
- 25942, Chauncey Brewster Tinker, "The Translations of Beowulf\A Critical Bibliography" 
- 40852, Ezra Pound, "Instigations\Together with An Essay on the Chinese Written Character"

For analysis, I split my overall corpus into two subcorpora:
- MC: More canonical poets (Two or more publications in this selection from Project Gutenberg)
- LC: Less canonical poets (Only one publication in this selection from Project Gutenberg )

I use topic modeling, stylometry, and word frequency analysis to interpret these corpora. Overall, I argue that, while certain intriguing overlaps exist, my results show no convincing cohesion that would justify the existing scholarly portrait of literary modernism.

All of this can be founded treated in greater detail in my research paper in the "deignan_final_project_files" folder: 
*"Thomas Deignan ENGL6122 Final Paper.docx"*

**All results can be found and/or replicated in the notebooks in the "deignan_final_project_notebooks" folder. All necessary files to upload can be found in the "deignan_final_project_files." Which files to use are clearly identified in the notebooks. Furthermore, all necessary Python dependencies and imports are contained within the notebooks.**

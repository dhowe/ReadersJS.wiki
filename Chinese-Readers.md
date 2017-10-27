*Please note:* Development for Chinese readers is currently being carried out on the `shanghai` branch.

# Chinese Readers for Readers Live

During Fall 2018, with research assistance from Sally, John has been working with a Chinese translation of 'The Image' from Samuel Beckett's _How It Is_. Bibliographic details as follows:

Beckett, Samuel. ‘形象 = the Image = Xingxiang.’ Translated by 余中先. In _是如何 = Comment C’est = How It Is = Shiruhe_. 贝克特选集 = Selected Works of Samuel Beckett = Beikete Xuanji, 132-137. Changsha: Hunan Wenyi Chubanshe, 1991.

Development as of commit `b5cdbf9` should be taken as somewhat 'quick and dirty':
* Spaces were added to the Chinese text in order to allow the existing layout manager to treat characters as words.
* Python NLTK was used to quickly provide a frequency distribution of bigrams, `cn-bigrams.js`, using the text itself as corpus.
* A hack of the grid's `neighborhood()` method was added, `charNeighborhood()` which allows characters(as-if-words) to have NW, NE, SW, and SE neighbors (which they otherwise wouldn't).
* A hack of the Perigram Reader, provisionally named Markov Jumper, was made which simply checks for the text's own bigrams in the reader's (diagonally-extended) neighborhood and allows meandering in viable non-easterly directions.
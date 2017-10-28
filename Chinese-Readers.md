*Please note:* Development for Chinese readers is currently being carried out on the `shanghai` branch.

# Chinese Readers for Readers Live

During Fall 2017, with research assistance from Sally, John has been working with a Chinese translation of 'The Image' from Samuel Beckett's _How It Is_. Bibliographic details as follows:

Beckett, Samuel. ‘形象 = the Image = Xingxiang.’ Translated by 余中先. In _是如何 = Comment C’est = How It Is = Shiruhe_. 贝克特选集 = Selected Works of Samuel Beckett = Beikete Xuanji, 132-137. Changsha: Hunan Wenyi Chubanshe, 1991.

Development as of commit `b5cdbf9` should be taken as somewhat 'quick and dirty':
* Spaces were added to the Chinese text in order to allow the existing layout manager to treat characters as words.
* Python NLTK was used to quickly provide a frequency distribution of bigrams, `cn-bigrams.js`, using the text itself as corpus.
* A hack of the grid's `neighborhood()` method was added, `charNeighborhood()` which allows characters(as-if-words) to have NW, NE, SW, and SE neighbors (which they otherwise wouldn't).
* A hack of the Perigram Reader, provisionally named Markov Jumper, was made which simply checks for the text's own bigrams in the reader's (diagonally-extended) neighborhood and allows meandering in viable non-easterly directions. (John intends to allow this reader, sometimes, to jump ahead in the text when it comes to a character that collocates relatively frequently with (apart from the character to its east) another character further on in the text. Hence the name: Markov Jumper – it follows a bigram Markov model but visualizes the 'jumps'.)

## Future Proposed Development

The above configuration does not treat Chinese texts in a manner that is commensurate or 'translationally correspondent' with the existing Readers of English alphabetic texts. We should consider the following implementations:
* Enhancing the layout manager to be able to set Chinese text without spaces (retaining character boundaries but also ...)
* We should explore a way to layout Chinese text with segmentation/tokenization based on or derived from the `StanfordSegmenter` for Chinese. (cf. for example https://www.quora.com/How-does-Python-NLTK-process-Chinese). Our cells would be the segments parsed out by such a segmenter. Characters would be set without spaces and also in regular, even-length lines (note: it would be possible for a parsed segments or tokens to be laid out/typeset across two lines/enjambed, whereas this does not happen in western/alphabetic typesetting other than in the case of hyphenation) but information about where the 'word' breaks occurred would be encoded in the date structures. Then ...
* A new `cnNeighborhood()` method would be implemented that would approximate to the type of neighborhood method we have for English (alphabetic) languages except that 'word length' would always be at a character- rather than a letter-level resolution (easier to compute).
* Chinese (as opposed to Chinese-character) readers would then be implemented. These would move from one Stanford-parsed Chinese word to another on the basis of ...
* Another big problem: the source of relative frequency data for Chinese that is based on 'word' units as opposed to character units (assuming either of these different types of data is actual available ... where from? And what does 'Google' do?).
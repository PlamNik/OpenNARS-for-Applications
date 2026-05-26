This is an English input channel for OpenNARS for Applications using pre-installed Natural Language Processing 'spaCy' library ver. 3.8.14 and pre-downloaded manually ("offline") statistical model: 'en_core_web_lg'.

The proposed 'english_to_narsese_spaCy.py' solution can be used as an alternative to the 'english_to_narsese.py' using Natural Language Processing NLTK v3.4.5, v3.5 (Natural Language Toolkit) library and for comparison.

Authors Winner Olabiyi, Godwin Olaoye and Oluseyin Daniel of: "Natural language processing (nlp) with nltk and spacy" (Dec. 2024), argue that:
"Two of the most prominent libraries for NLP are NLTK (Natural Language Toolkit) and spaCy. Both are powerful and flexible tools that support a wide range of NLP tasks, but they have different strengths and design philosophies."
"Together, NLTK and spaCy serve complementary purposes. NLTK is great for prototyping, learning, and experimenting, while spaCy excels in deploying high-performance NLP models in production environments. By combining the strengths of both, developers can build sophisticated NLP systems that are not only accurate but also scalable and efficient."

This 'english_to_narsese_spaCy.py' solution also helps the resolution of some english questions forms, like sentences starting with: "Who", "What", "Where", "Is", "Are", "Am", "Do", "Does", "Did", "Have", "Has", "How", "Can", etc.

It has been tested with: "OpenNARS-for-Applications-master" 
https://github.com/opennars/OpenNARS-for-Applications
Authors: Hammer, P., & Lofthouse, T. (2020, September). [‘OpenNARS for Applications’: Architecture and Control](https://www.researchgate.net/publication/342713626_%27OpenNARS_for_Applications%27_Architecture_and_Control). In International Conference on Artificial General Intelligence (pp. 193-204). Springer, Cham.


How to install spaCy in Linux, Ubuntu 22:

...:~$ sudo pip3 install spacy

How to try spaCy installation:

...:~$ sudo python3
Python 3.10.12 (main, Jan 17 2025, 14:35:34) [GCC 11.4.0] on linux
Type "help", "copyright", "credits" or "license" for more information.
>>> import spacy
>>> spacy.__version__
'3.8.14'

How to download English language statistical model "en-core-wen-lg" (requires about 400.7 MB disk space

...:~$ sudo python3 -m  spacy download en_core_web_lg

Usage:
It is used in the same way as the generic 'english_to_narsese.py' file, after installing spaCy and obtaining the statistical model "en-core-wen-lg".
...

sudo python3 english_to_narsese_spaCy.py | ./NAR shell 

***with legacy English NLP shell and syntax highlighting:***

```
sudo python3 english_to_narsese_spaCy.py | ./NAR shell | sudo python3 colorize.py

**How to run an example file:**
English: (tested with spaCy' library ver. 3.8.14)

```
sudo python3 english_to_narsese_spaCy.py < ./examples/english/story1.english | ./NAR shell


***where the output can be logged simply by appending***

```
> output.log
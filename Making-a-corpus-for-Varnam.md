## Terms

* Corpus: A corpus is a language resource consisting of a large and structured set of texts.
* ml: Malayalam scheme identifier. Varnam scheme identifier doesn't necessarily need to be a [language code](https://en.wikipedia.org/wiki/List_of_ISO_639-2_codes). Example: `ml-inscript` scheme exists too (for Malayalam with inscript layout).
* Frequency: How much a certain word is occuring
* Confidence: When varnam predicts, it picks words sorted by the highest confidence. This value of a word increases as user chooses it more [This process is called varnam learn].

## Importing New Words Into Varnam

### Ordinary File [Learn]

Varnam can import Indic language words from a file :
```
varnamc -s ml --learn-from-file filename.txt
```
`filename.txt` can be any kind of file, an HTML web page or any digital file where there are words to learn. Varnam finds words, calculate the frequency of that word in the file and learns from it. The **frequency determines the confidence** of that word i.e if the word "ഒരിക്കൽ" (orikkal) is found in the file 100 times and "ഒരിടത്ത്" (oriTathth) is found 50 times, then after learning, `varnamc -s ml -t ori` gives :
```
ഒരിക്കൽ
ഒരിടത്ത്
ഒരി
```

### Frequency File [Learn]

A frequency file looks like this (`<word> <frequency>`) :
```
മലയാളം 120
ഒരിക്കൽ 100
ഒരിടത്ത് 50
```
This file can be imported to Varnam with the same command :
```
varnamc -s ml --learn-from-file word-frequency.txt
```
What's different here is that the second frequency value is already calculated. These files are available [here](https://github.com/varnamproject/libvarnam#word-corpus).

### Trained File

Importing words using the two options above can be slow depending on the number of words, because Varnam has to learn and make patterns from each of those words.

An alternative is to import trained files. A trained file is an output from an existing Varnam installation. You can get an export from your Varnam installation with :
```
mkdir folder
varnamc -s ml --export-full -d folder
```
Exporting might take a lot of time depending on the amount of words your Varnam installation have.

The exported files can be imported to another Varnam installation with :
```
varnamc -s ml --import-learnings-from 0.words.txt
```
This import will be considerably faster than importing using the learn methods above.
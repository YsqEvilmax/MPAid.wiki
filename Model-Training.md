To train the Maori language model efficiently and successfully, I wrote some scripts to do the training things automatically and also organized them tidily into a folder named HTK. Before this, I have suffered a lot from reading the heavy HTK book and others' training diaries.
I believe that it is meaningless to do the repetitive work again and again; therefore, I made these scripts in HTK folder and hope they can make your life easier!

Please **DONT** change any code on the scripts in HTK folder unless you have background knowledge about writing **batch** and **perl** scripts.

to be continuing...

# Organization
**"Original" means this is the necessary folder**
**"Created" means this is the automatically created folder.**

HTK/Batches/  ----  containing all the batch files, which can help you train a language model automatically.
HTK/Dictianries/  ----  containing lexicon.txt, whcih defines all the words in your dictionary as well as their pronunciation. These words need to be sorted alphabetically.
HTK/Grammars/  ----  containing Grammar.gram file to let you define the grammar for recognition.
HTK/HMMs/  ----  containing the language models you have trained, initally only have hmm0 and hmm4. 
HTK/Params/  ----  containing the parameters you will use in the training process.
HTK/Perls/  ----  containing all the perl scripts.
HTK/Tools/  ----  containing all of the tools compiled from HTK.



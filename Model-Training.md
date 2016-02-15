**This section is only for those advanced users who are familiar with HTK and want to train their own language model.**

To train the Maori language model efficiently and successfully, I wrote some scripts to do the training things automatically and also organized them tidily into a folder named HTK. Before this, I have suffered a lot from reading the heavy HTK book and others' training diaries.
I believe that it is meaningless to do the repetitive work again and again; therefore, I made these scripts in HTK folder and hope they can make your life easier!

Please **DONT** change any code on the scripts in HTK folder unless you have background knowledge about writing **batch** and **perl** scripts.

# Organization
**Important: the successful training relies heavily on the folder organization, therefore, please do neither move the folders/files nor change their names.**      

**Original (They are necessary and should be there by defualt)**    

1. HTK/Batches/  ----  containing all the batch files, which can help you train a language model automatically.
2. HTK/Dictianries/  ----  containing lexicon.txt, whcih defines all the words in your dictionary as well as their pronunciation. These words need to be sorted alphabetically.
3. HTK/Grammars/  ----  containing Grammar.gram file to let you define the grammar for recognition.
4. HTK/HMMs/  ----  containing the language models you have trained, initally only have hmm0 and hmm4. 
5. HTK/Params/  ----  containing the parameters you will use in the training process.
6. HTK/Perls/  ----  containing all the perl scripts.
7. HTK/Tools/  ----  containing all of the tools compiled from HTK.

**Created (They are automatically created during the training process)**   

1. HTK/Evaluations/  ----  containing the result of language model evaluations.
2. HTK/MFCs/  ----  containing all of the MFC files, which has the HTK-readable information of an audio recording.
3. HTK/MLFs/  ----  containing all of the MLF files, which has the important output from HTK.

# Usage

The "%HTK%Batches" folder is your workbench, where contains all the batch files that you need to train your own language model.

**Notice: This HTK folder is generated for MPAid specially. If you want to create your own language model, please provide your training recordings and lexicon dictionary (replace "%HTK%Dictionaries\lexicon.txt" by yours). The files in "%HTK%HMMs/hmm0" and "%HTK%HMMs/hmm4" need to be adjusted accordingly.** 

1. ‘DataPreparer.bat’ is the batch file used to create the grammar files, dictionaries and mfc files, .mlf files which are necessary in order to generate HMM models. It needs the address of the audio recording as the input, whose name is in the format of "xxx-xxx-content-xxx.wav".

2. ‘HMMGenerator.bat’ is the batch file used to generate all the HMM models starting from 0 to 15 by itself.

3. ‘ModelEvaluator.bat’, it needs address of the audio recording as input and after evaluation it stores results of static recognition (used by MPAid) in "%HTK%Evaluations".

4. ‘Livetest.bat’ is the batch file used for live recognition, just double click it and start the live testing of the created HMM models.

5. ‘RecordingRenamer.bat’ batch file renamed the old recording as follows: R001M → oldfemale-word-hau-R001M. You can change the mapping between old and new names by editing the hex table in the relevant perl script.
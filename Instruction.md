# Overview
The UI of  MPAid can be roughly divided into 3 parts. They are, namely, recording list on the left bottom, operation panel on the right bottom and menu bar on the top.

![MPAid](https://github.com/YsqEvilmax/MPAid/blob/master/MPAid/Resources/Instruction/MPAid.jpg)

# Recording List
The recording list reflects the recordings stored in database directly. You can change the recording list by choosing different combination of filters.

![Recording List](https://github.com/YsqEvilmax/MPAid/blob/master/MPAid/Resources/Instruction/recordinglist.JPG)

1. Choose different combination of filters, the content in recording list will be changed accordingly.
2. Double click item in recording list to play the related audio recording. If there are more than one audio recordings for one word in database, the MPAid will try to play different one each time when you double clicked.

# Operation Panel
The operation panel has 3 tabs. 

## Video Player
The first one is video player, which can help you play video recording of the words if you have uploaded any to the database.

![Video Player](https://github.com/YsqEvilmax/MPAid/blob/master/MPAid/Resources/Instruction/videoplayer.JPG)

1. Choose a word in recording list
2. Click play button to play the related video recording (if there is any in database).
3. Click pause button to pause the player
3. Click stop button to stop playing. 

## Recognizer
This panel can help you practice your Maori pronunciation with a embedded Maori speech recognition system.

![Recognizer](https://github.com/YsqEvilmax/MPAid/blob/master/MPAid/Resources/Instruction/recognizer.JPG)

1. Choose a audio input device on your local machine. If there is none, push "refresh" button and try again.
2. Click "Record" button to record you pronunciation and click "Stop" button to stop recording. Your speech will be stored locally and appear in the left list.
3. Click "Delete" button to delete any recording that you don't want anymore in the left list.
4. Click "Analyze" button to see the detail evaluation of your pronunciation.
5. Click "From file" button to see the recordings stored locally. 
6. Click "Show Score Report" button to see the overall evaluation of your pronunciation.

### Recognition Result
The recognition result dialog will pop up until you click the "Analyze" button on recognizer.

![Recognition Result](https://github.com/YsqEvilmax/MPAid/blob/master/MPAid/Resources/Instruction/recognitionresult.jpg)

1.The word you have select from recording list will be updated in the textbox automatically. If it is not what you have just pronounced, you can change the word in this textbox directly and the analysis in below will be changed accordingly.
2.Click "OK" button to accept and record this recognition; otherwise, click red cross on the right top to discard the result. 

## Pronounciation Aid
This panel is used as a link to a fomant plot which is written in Python.

![PronunAid](https://github.com/YsqEvilmax/MPAid/blob/master/MPAid/Resources/Instruction/pronunaid.JPG)

1. Click the "open fomant plot" button to pop up the fomant plot.

# Menu Bar
## Configurations
### System Settings
The MPAid relies heavily on its system configurations since some 3rd-part systems are embedded. By clicking "Config -> System", you will see a dialog which can help you set those paths of 3rd-part systems.

![System Dialog](https://github.com/YsqEvilmax/MPAid/blob/master/MPAid/Resources/Instruction/system.jpg)

### Recordings
The first time when you run MPAid, this application will initialize a local database and upload all the recording files in %MPAid%Audio folder to this database automatically. That is the reason why it takes more seconds when you run it first time on your local machine.

#### Upload
If you click the tool bar "Config -> Recording -> Upload" on the top of MPAid, a dialog like this will be popped out, helping you upload your customized recordings to the database.

![Upload Dialog](https://github.com/YsqEvilmax/MPAid/blob/master/MPAid/Resources/Instruction/upload.jpg)

### Rename
The recordings used by MPAid need to be named in a certain format. The rename dialog, which can be called by clicking "Config -> Recording -> Rename" on the top of MPAid, is able to help you rename recordings.

![Rename Dialog](https://github.com/YsqEvilmax/MPAid/blob/master/MPAid/Resources/Instruction/rename.jpg)


1. Click "..." button to pick an audio/video recording from your local machine.
2. Fill all the blanks below by meaningful content.
3. Click "Test" button to check if it is the audio file that you want to rename.
4. Click "Rename" to rename or "Cancel" to exit.

 
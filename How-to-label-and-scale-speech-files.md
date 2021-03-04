# Scaling
The sound files have to be saved in wav format with a 32 bit depth and a sampling rate of 16 kHz (based on the used features/processing).
FADE interprets a level of 0 dB FS as 130 dB SPL. 
Scale your signals according to that (e.g. to -65 dB FS for 65 dB SPL).
Place the speech files in the source/speech directory of your project.
Place the noise file(s) in the source/noise directory of your project.

# Labeling
Each word in a sentence has to be represented in the name of the sound file, this follows a logic
- Words can be replaced with numbers or letters (e.g., "peter has five old shoes" -> "abcde.wav", "ph5os.wav", or "00482.wav")
- Capital letters/words are ignored when determining the threshold (e.g., ignore peter in "peter has five old shoes" -> "Abcde.wav", "Ph5os.wav", or "P0482.wav")
- Word mode is used if words are seperated by a '-'
    - If in word mode, the orderd mode is used if the file starts with a '#', i.e., for speech tests with a fixed number of words and grammar  (e.g., "peter has five old shoes" -> "#peter-has-five-old-shoes.wav")
    - If '#' is omitted, the unordered mode is used, i.e., words do not have a fixed position, thus keyword spotting is used (e.g., "peter has five old shoes" -> "peter-has-five-old-shoes.wav")
- A weighting, i.e., the relevance for the words can be added to the wav files using a '_w' followed by the weights separated by a ',' (weights should add up to 1)

# Examples
- Matrix sentence tests (ordered, all words considered):
    - 'Peter bekommt vier grüne Messer'     -> '00456.wav' OR '#0-0-4-5-6.wav' OR '#peter-bekommt-vier-gruene-messer.wav'
    - 'Nina malt acht rote Steine'     -> '99308.wav' OR '#9-9-3-0-8.wav' OR '#nina-malt-acht-rote-steine.wav'
- Gösa (word mode, ordered, weighted, all words considered):
    - 'Wir bieten alle Grössen an.'     -> '#wir-bieten-alle-groessen-an_w0.1077,0.2479,0.1487,0.2479,0.2479.wav'.
    - 'Jetzt wird das Fundament gelegt.'     -> '#jetzt-wird-das-fundament-gelegt_w0.1159,0.1659,0.1904,0.2575,0.2704.wav'
- Gösa (word mode, unordered, weighted, all words considered):
    - 'Jetzt wird das Fundament gelegt'     -> 'jetzt-wird-das-fundament-gelegt_w0.1159,0.1659,0.1904,0.2575,0.2704.wav'
- Gösa (word mode, unordered, weighted, some words ignored):
    - 'Jetzt wird das Fundament gelegt'     -> 'jetzt-wird-DAS-fundament-gelegt_w0.1159,0.1659,0.1904,0.2575,0.2704.wav'
- Grid corpus (ordered, some words ignored)
    - 'Bin white in M 5 soon'     -> 'BwIm5S.wav' OR '#BIN-white-IN-m-five-SOON.wav'
    - 'Set white in V 9 again'     -> 'SwIv9A.wav' OR '#SET-white-IN-v-nine-AGAIN.wav'
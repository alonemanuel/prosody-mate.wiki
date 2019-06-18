### What types of inputs do we have?
1. Speaking to the PC,
2. Speaking through a microphone to the PC,
3. Files already existing on the PC.

### What types of data do we have?
1. wav files,
2. Sample rate + signal,
3. MFCCs,

### How do the different modules work with data?
* Recorder sees nothing (but does hear) and translates into .wav file paths.
* DataGetter sees nothing (but knows where to find files) and translates into .wav file paths.
* Preprocessor sees .wav file paths and translates into (MFCCs/ signal/ other features) data, as a numpy array.
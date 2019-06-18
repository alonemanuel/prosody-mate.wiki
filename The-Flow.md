## Front-end Flow
### User POV
1. Press a button to record yourself and send it to the other side.
2. Receive a voice recording message from the other side.
3. Tap to listen to the recording.
4. Emojies fly across the screen according to the emotion conveyed.

### Program POV
1. The recording button is pressed > `Recorder.record()` is invoked.
2. The `Recorder` instance then saves the recording in a .wav file and returns it's path.
3. `Learner.predict(recording_path)` is invoked.
4. `self.Preprocessor.preprocess(recording_path)` is invoked to get a numpy array of features.
5. The Learner (=model) then predicts the label and returns it.

***
## Back-end Flow
### User POV
1. The training data is gathered locally using `DataGetter`.
2. Raw data (=file names) is fed into `ModelSelector`.
3. `ModelSelector.select_model(raw_data)` is invoked. 
4. `self.explore_models()' is invoked.
5. `explore_models()` then selects the best model and returns it (unfitted).
6. `Learner.fit(all_data)' is invoked which learns *all the data*.
7. The learner is supplied to the Manager module which runs the show.

### Program POV
1. 
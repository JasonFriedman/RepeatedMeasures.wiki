The following sample experiments are included to demonstrate how to use the package. Each sample experiment also includes sample data (collected by Jason Friedman).

Experiment | Description | Stimulus | start trial | response | recording device 
-----------|-------------|----------|-------------|----------|-----------------
MouseWords | Static targets (pictures) and audio word - move to the word being played |	images | mouse click in box | mouse enters box | mouse
MaleFemale | Male / female identification task | images	 | space bar | keyboard | keyboard
MaleFemaleOpto | Male / female identification task, but using the Optotrak | images | foot pedal / button press |	target on screen | optotrak
CopyShapes | Copy shapes on the tablet, where the endpoint sometimes jumps | images | stylus button | dummy | tablet
CopyMovements | Video and dots, copy the movement with your arm	| videos / dots | pedal | dummy | optotrak
recordVideo | Text stimuli - perform the gesture written on the screen | text | pedal | dummy | video + optotrak
ShowHand | Virtual rubber hand	| VR | keyboard | dummy | cyberglove + fastrak
LibertyImages | Male / female identification task, using the Liberty | images | finger placed at a start location | finger touches one of two end locations | Liberty

To run the sample experiments, change to the sampleexperiments directory, add 'matlab' to the path, and run the appropriate program (e.g. runMouseWords):

```
cd sampleexperiments
addpath('matlab');
runMouseWords
```

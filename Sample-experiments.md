The following sample experiments are included to demonstrate how to use the package. Each sample experiment also includes sample data (collected by Jason Friedman).

Experiment | Description | Stimulus | start trial | response | recording device 
-----------|-------------|----------|-------------|----------|-----------------
CentreOut | Make centre-out movements (from a central target to targets arranged in a circle) | text (targets should be physically drawn on the tablet) | pedal | reaching the target 10 times | graphics tablet (Wacom)
CopyMovements | Video and dots, copy the movement with your arm	| videos / dots | pedal | dummy | optotrak
CopyShapes | Copy shapes on the tablet, where the endpoint sometimes jumps | images | stylus button | dummy | tablet
LibertyImages | Male / female identification task, using the Liberty | images | finger placed at a start location | finger touches one of two end locations | Liberty
MaleFemale | Male / female identification task | images	 | space bar | keyboard | keyboard
MaleFemaleButton | Male / female identification task | images	 | automatically | buttons connected to DAQ | button box connected to DAQ
MaleFemaleOpto | Male / female identification task, but using the Optotrak | images | foot pedal / button press |	target on screen | optotrak
MaleFemaleTrakStar | Male / female identification task, but using the trakStar. At the start of the trial, you need to define the target locations (e.g. stickers on a table) | images | finger at starting position |	target in space | optotrak
MouseWords | Static targets (pictures) and audio word - move to the word being played |	images | mouse click in box | mouse enters box | mouse
RecordVideo | Text stimuli - perform the gesture written on the screen | text | pedal | dummy | video + optotrak
ShowHand | Virtual rubber hand	| VR | keyboard | dummy | cyberglove + fastrak

To run the sample experiments, change to the sampleexperiments directory, add 'matlab' to the path, and run the appropriate program (e.g. runMouseWords):

```
cd sampleexperiments
addpath('matlab');
runMouseWords
```

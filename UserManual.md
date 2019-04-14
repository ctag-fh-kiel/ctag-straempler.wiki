# CTAG Strämpler User Manual

## User interface

### Software
Navigate all menus with the rotary encoder. Enter/leave a menu with either a long push (main menus) or a short push (sub menus) of the rotary encoder button.

### Hardware
tbd

## Configuration
In order to be able to use the freesound.org connectivity and the custom sound upload option, you need to setup the WiFi connectivity of your module. You can do this by navigating to the ```more->settings``` menu.
- Set your WiFi SSID + password.
- Obtain and set your [freesound.org access token](https://freesound.org/docs/api/authentication.html) in the configuration menu.

## Quick start

Now download some sounds from freesound in the ```Sample->ID``` menu by entering the freesound soundfile id. The soundfile is downloaded as high quality preview .mp3 to the inserted SD-card. If you want to cancel, long press (before starting download). Depending on the size of the sound file and your internet connection, the download may take a while.

Assign the soundfile to a voice slot in the ```Slot``` menu, when a fresh .mp3 sound is assigned, the soundfile first needs to be decoded into a raw sample format. This may take a while as well, depending on the size of your sound file.

Once assigned, you can start trigger the playback of your sound file for each voice by pressing the ```TRIG 0 or TRIG 1``` button. You've made it so far?Congratulations!

## Play menu

#### Voice 0|1 page
In the play menu one can select to edit all voice parameters. First choose the voice to be edited 0|1. 

- Trig type
    - Gate mode, voice is played as long as TRIG is depressed / active. Release stops playback.
    - Latch mode, voice is played once TRIG is depressed and released. Stop playback by another press / release cycle.
- Volume
    - Set playback volume.
- Pan
    - Set left / right panning.
- Pitch 
    - Set the pitch of your sample in +/- 12 halftones.
- Pitch CV
    - If enabled pitch of voice is controlled by CV inputs 1 (voice 0) and 2 (1V/Octave -1.5V ... 5V input).
- Playback speed
    - Set sample playback speed +/- 100%. 
- Distortion
    - On / off, a tanh approximation is used for saturation, set levels with drive.
- Delay send
    - Set send level of voice for delay effect.

#### Filter page
#### ADSR page
#### Playmodes page

### Effects

### CV Matrix

## Slot menu

## Sample menu

## Preset menu

## More menu


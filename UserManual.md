# CTAG Strämpler User Manual

## User interface

### Software
Navigate all menus with the rotary encoder. Enter/leave a menu with either a long push (main menus) or a short push (sub menus) of the rotary encoder button.

### Hardware
Strämpler has a stereo audio input (to the lower left), a stereo output (next to the input), two trigger inputs (below the trigger buttons) and eight CV inputs (lower right block of jacks). The menu can be navigated with a rotary encoder (right from the display). The audio in level can be adjusted with a potentiometer just above the audio in jacks. Sounds can be triggered either using external trigger voltage (e.g. pulses 0V...5V) or the trigger buttons. Sound parameters can be tweaked using external CV. Those eight inputs are assignable through a modulation matrix to various different parameters. CV in 1+2 accept -1.5V...5V input voltage range, CV3+4 go from -5V...+5V, CV5-8 are unipolar going from 0V...5V. CV5-8 are also adjustable in conjunction with the 4 potentiometers above the jack section. A WiFi antenna is located at the top right corner.

![Strämpler harware UI](img/straempler-ui.jpg)

## Configuration
In order to be able to use the freesound.org connectivity and the custom sound upload option, you need to setup the WiFi connectivity of your module. You can do this by navigating to the ```More->Settings``` menu.
- Set your WiFi SSID + password.
- Obtain and set your [freesound.org access token](https://freesound.org/docs/api/authentication.html) in the configuration menu.
- Set your time zone (CET +/- 12), used for time stamping auf audio files.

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
In this page you can set the filter parameters for the active voice. The filter is implemented as a cascade of two 2nd order biquads, one as a lowpass one as a highpass, allowing for either low/ high or band pass characteristic. Parameters are filter *base frequency*, *filter bandwidth* and *filter Q*. 

#### ADSR page
In this page you can set the amplitude envelope of the active voice. The envelope is implemented as attack, decay, sustain, release generator. Set parameters such as *attack time*, *decay time*, *sustain level* and *release time*. 

#### Playmodes page
Here you can adjust the way, how your sample is played. 
- single-shot, i.e. the sample plays through once, good e.g. for drums.
- loop, i.e. the sample is looped.
- ping pong, i.e. the sample is play forward and then reverse played.

Start point is the position where sample playback starts once triggered. Loop end is loop end point, loop start is loop start point. Loop position moves the entire loop section.

### Effects

#### Delay
The delay is added to the sum output. Each voice can send a signal to the delay using the send level in the respective voice menu.

The delay behaviour is *digital*, i.e. when changing the delay time, digital artifacts are audible. This can be used as a synthesis effect on its own, if desired.

Mode allows to chose from a stereo delay, left / right position selected by pan, and a ping pong stereo delay, spread selected by pan. 

Adjust the delay feedback, resulting in a longer tail.

Adjust the delay volume, to tune the overall presence of the effect in the sum signal.

#### External in
Allows to insert an external audio in. A pending feature of Strämpler is to sample the incoming signal to SD-card and allow to upload to freesound as well as playback sampled files.

At this point, the external signal can merely be added to the sum signal, adjusted in volume, panned and fed as send into the delay path.

You may use the external functionality to mix another eurorack synth signal (it however will undergo a delay of one DSP buffer, which is approx. 1ms).

### CV Matrix
This is one of the most powerful features of Strämpler. You can select almost any parameter destination to be modulated by external CV.

- CV1+2 are hardwired for pitch control of voice 0+1, CV input ranges from -1.5V to +5V.
- CV3+4 can be routed to arbitrary parameters, CV input ranges from -5V to +5V.
- CV5-8 can be routed to arbitrary parameters, CV input ranges from 0V to +5V. Values can be adjusted without external input by using the knobs 5-8. Knobs can tweak CV input level and offset when external input voltage is applied.

Amount in the CV matrix can be used to attenuate the CV signal.

|CV Destination      | Description |
|--------------------|-------------|
|V0/1 Volume|Level of the voice during playback|
|V0/1 Pan|Voice panning|
|V0/1 PB Speed|Voice playback speed of voice ranging +/- 100%|
|V0/1 Dist Drive|Voice distortion level (distortion must be enabled)|
|V0/1 Dly Send|Voice send delay level|
|V0/1 F. Base|Voice filter base frequency|
|V0/1 F. Width|Voice filter bandwidth|
|V0/1 F. Q|Voice filter resonance, Q|
|V0/1 Attack|Voice ADSR attack time|
|V0/1 Decay|Voice ADSR decay time|
|V0/1 Sustain|Voice ADSR sustain level|
|V0/1 Release|Voice ADSR release time|
|V0/1 Start|Voice playback start position|
|V0/1 Loop Start|Voice playback loop start position|
|V0/1 Loop End|Voice playback loop end position|
|Dly Time|Delay time|
|Dly Pan|Delay pan|
|Dly Feedback|Delay feedback, here a high CV corresponds to values slightly larger than 1, resulting in signal buildup|
|Dly Volume|Delay volume|

## Slot menu
In the slot menu you can assign a sample file to your voice. Choose either from freesound.org samples or user samples.

## Sample menu
In this menu you can download samples.

#### Freesound
- Tag menu not implemented yet.
- ID menu enter the unique identifier of your freesound sound.
- Text menu not implemented yet.

#### User
If *user* is selected, you can discover your Strämpler using the MDNS name (it announces itself to your local network on WiFi access), current default name is http://ctag-modular . Just navigate with a host PC with your web browser to this address and Strämpler will tell you to upload your own sample files. Currently, only 16 bit signed int raw stereo files are supported. If you cannot access the module through your browser by entering above name you may need to enter its IP address assigned by your router, possibly your network has firewall restrictions.

## Preset menu
The Strämpler lets you save up to 900 Preset divided into 30 banks á 30 presets. 

Banks are persisted onto the sdcard in `JSON` format, located in the folder `/sdcard/banks/`.

On entering the preset menu you are greeted with the tabs `Presets` and `Banks`

#### Presets
  This is where you manage the presets of a loaded bank.
  * Load: 
    * load a preset
  * Save: 
    * save current settings to a preset
  * New: 
    * create new preset with current settings
    * max. 12 characters long, unique name
    * confirm process by selecting **=**
  * Delete: 
    * delete a preset
    * **you cannot delete the active preset**
  * Reset:
    * reset current settings to default settings
  
#### Banks 
  This is where you manage your banks.
  * Load:
    * load a bank
    * will always load first preset of bank aswell
  * New:
    * create a new bank
    * max. 8 characters long, unique name
    * confirm process by selecting **=**
    * a new bank will always be initialized with a default preset
  * Delete:
    * delete a bank
    * **you cannot delete the active  bank**

## More menu
### Settings

This is the submenu to configure general settings. Having a IoT capable device you would want to configure the WiFi-Settings aswell as the freesound access token, so the Strämpler can be used to its full potential. 

* SSID
  * Set your WiFi-SSID
* Password
  * Set your WiFi-Password
* Api Key
  * Set your [Freesound access token](https://freesound.org/docs/api/authentication.html)
* Timezone
  * Set your time zone (CET +/- 12), used for time stamping auf audio files

The *Input-Menu*: Selecting *SSID*, *Password* or *Api Key* will prompt you with a new menu, in which you'll be able to input the chosen setting.

Available actions:

* Rotating
  * Gives you the next number/character
  * Ordered: **=** -> numbers -> letters -> special characters 
* Short press
  * Confirms character
* Long press
  * Gives upper case of chosen letter
* Character **=** 
  * Confirms input and returns to settings menu
* Character **^** 
  * Leaves menu without confirming input
* Character **<** 
  * Deletes character


## About
The Freesound-Sampler project was started by Prof. Dr. Robert Manzke, Philip Lamp and Niklas Wantrupp for the CTAG working group at the University of Apllied Sciences Kiel. The main goal was to evaluate the performance of the esp32 microcontroller with processing realtime audio. In the course of the project we realized, that the esp had more power than expected so we started implementing more and more features.

By the time writing the sampler has the following features:

* Download Sounds with the help of the Freesound-API (tag based)
* Convert Sounds to RAW PCM Format
* 32-Bit floating point processing
* 24-Bit DAC
* Caching audio to reduce memory usage
* 2 voices for playing back
* 3 Play-Modes (Single-Shot, Loop, Loop PingPong)
* ADSR-Envelope, Pan, Pitch (+/- 12 st), Playback Speed (+/- 100%), Tanh-Distortion, Coupled Lp-Hp Filter, Stereo-Delay
* Mod-Matrix with 6 CV-Sources
* 4 assignable Potis
* UI with the ability to modify all FX parameters
* Preset-Menu

We are looking forward to finding new contributers to push this project even further.
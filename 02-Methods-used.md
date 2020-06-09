## METHODS

### Audio Recording

* we used 12 passive acoustic monitoring (POM) devices: microSoundRecorder https://forum.pjrc.com/threads/52175-Audio-Recording-Logging-to-SD-card-gt-microSoundRecorder?p=208945&viewfull=1#post208945
* microSoundRecorder: DIY Audio Recorder which uses an ICS43434 I2S microphone at 48ksps sample rate & 16bit: the measured noise level is 64dBFS across full audio bandwidth. Devices are made water-resistant by putting the whole device (including the mic) into a zip plastic bag.
* 12 recorders were put into the field from March 26th 2020 to April 2nd 2020 and programmed to record every day from 04:00-09:00 and 17:00-22:00 CET. 

### Field sites

* Field site is situated in the eastern part of Germany, Dresden, Dresdner Heide, a 10km x 10km large mixed coniferous and deciduous forest area

### Focal bird species

* species of interest is the Eurasian Pygmy Owl Glaucidium passerinum

### Statistical analysis

* I use the statistical platform R in combination with R-Studio with the packages monitoR, warbleR, bioacoustics, tuneR, and seewave  
* The analysis method we use here is bin matching. A recording is processed with subsequent FFTs (Fast Fourier Transforms) in order to produce spectograms of the recording. Then the recordings spectrogram is compared with the reference (training) spectrogram(s) and an ID score is calculated which describes the matching of the pixels of the spectrogram. Although this is a simple method, it can be quite effective for simply structured calls. It also requires quite a lot of CPU power in order to be applied efficiently to a high number of files.    

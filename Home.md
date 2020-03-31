Welcome to the wiki for my approach on auto-ID of simply structured bird calls!

## PROBLEM DESCRIPTION

We use a set of 10 high quality audio recorders to record bird vocalizations for species identification and mapping. This field recording effort is aimed at highly endangered, sometimes cryptic bird species, often vocalizing at night. For this WIKI, we describe the process with the example of the **Eurasian Pygmy owl** _Glaucidium passerinum_ https://en.wikipedia.org/wiki/Eurasian_pygmy_owl

If you record bird vocals for a week or two with 10 to 20 recorders, you will probably have a nice spatially distributed dataset, BUT you will also have a whole hard disk filled with one hundred or even more gigabytes of WAV recordings. No one will ever have the time to listen to all these recordings in order to identify the birds (unless you also have access to the working power of one hundred cheap, well trained and really keen students . . .). So there is a strong need for an automated method to identify the bird of target in all your recordings from the field. Katz et al. described a simple, but effective way of doing this with the statistical software R and the library monitoR. 

## AIMS

* provide R code to set up a simple system that can automatically assign reliable ID scores for one selected target bird species to each WAV file recording made in the field. The system should be able to do batch processing, thus process large numbers of WAV files (in a folder on a hard disk for example), without needing manipulation from the user. The CPU time needed to assign the ID scores should not be higher than one tenth of the time needed to listen to the files directly :-)

## METHODS

* we used 10 passive acoustic monitoring (POM) devices: microSoundRecorder https://forum.pjrc.com/threads/52175-Audio-Recording-Logging-to-SD-card-gt-microSoundRecorder?p=208945&viewfull=1#post208945
* microSoundRecorder: DIY Audio Recorder which uses an ICS43434 I2S microphone at 48ksps sample rate & 16bit: the measured noise level is 64dBFS across full audio bandwidth. Devices are made water-resistant by putting the whole device (including the mic) into a zip plastic bag.
* Field site is situated in the eastern part of Germany, Dresden, Dresdner Heide, a 10km x 10km large mixed coniferous and deciduous forest area
* species of interest is the Eurasian Pygmy Owl Glaucidium passerinum
* 10 recorders were put into the field from March 26th 2020 to April 2nd 2020 and programmed to record every day from 04:00-09:00 and 17:00-22:00 CET. 
* The analysis method we use here is bin matching. A recording is processed with subsequent FFTs (Fast Fourier Transforms) in order to produce spectograms of the recording. Then the recordings spectrogram is compared with the reference (training) spectrogram(s) and an ID score is calculated which describes the matching of the pixels of the specrogram. Although this is a simple method, it can be quite effective for simply structured calls. It also requires quite a lot of CPU power in order to be applied efficiently to a high number of files.    

## ANALYSIS STEPS

* Training the system, so that it can identify the bird call in the recordings
* Classify your recording with the trained system

## TRAINING the system

In this example, we focus on very simply structured bird calls. This method is not applicable to structured bird songs and is focussed on only one single bird species. Please do not expect such a system to be able to identify the morning chorus at your site . . .

First, we looked for recordings which could be used as references. 


## CLASSIFICATION of files with the system

* for this purpose take WAV file audio recordings from the field
* 
*  

## RESSOURCES

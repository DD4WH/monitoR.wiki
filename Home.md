Welcome to the wiki for my approach on auto-ID of simply structured bird calls!

## PROBLEM DESCRIPTION

We use a set of 10 high quality audio recorders to record bird vocalizations for species identification and mapping. This field recording effort is aimed at highly endangered, sometimes cryptic bird species, often vocalizing at night. For this WIKI, we describe the process with the example of the **Eurasian Pygmy owl** _Glaucidium passerinum_ https://en.wikipedia.org/wiki/Eurasian_pygmy_owl

If you record bird vocals for a week or two with 10 to 20 recorders, you will probably have a nice spatially distributed dataset, BUT you will also have a whole hard disk filled with one hundred or even more gigabytes of WAV recordings. No one will ever have the time to listen to all these recordings in order to identify the birds (unless you also have access to the working power of one hundred cheap, well trained and really keen students . . .). So there is a strong need for an automated method to identify the bird of target in all your recordings from the field. Katz et al. described a simple, but effective way of doing this with the statistical software R and the library monitoR. 

## AIMS

* provide R code to set up a simple system that can automatically assign reliable ID scores for one selected target bird species to each WAV file recording made in the field. The system should be able to do batch processing, thus process large numbers of WAV files (in a folder on a hard disk for example), without needing manipulation from the user. The CPU time needed to assign the ID scores should not be higher than one tenth of the time needed to listen to the files directly :-)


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

Welcome to the wiki for this first approach on auto-ID of simply structured bird calls!

PROBLEM DESCRIPTION
We use a set of 10 to 20 high quality audio recorders to record bird vocalizations for species identification and mapping. This field recording effort is aimed at highly endangered, sometimes cryptic bird species, often vocalizing at night. For this WIKI, we describe the process with the example of the **Pygmy owl** _Glaucidium passerinum_.

If you record bird vocals for a week or two with 10 to 20 recorders, you have a nice spatially distributed dataset, BUT also you will have a whole hard disk with many hundreds Gigabytes of recordings. You cannot listen to all these recordings in order to identify the birds (unless you also have hundreds of cheap and really keen students at hand . . .). So there is a strong need for an automated method to identify the bird of target in all the recordings from the field. Katz et al. described a simple, but effective way of doing this with the statistical software R and the library monitoR. 

AIMS
* set up a simple system that can automatically assign reliable ID scores for one selected target bird species to each WAV file recording made in the field. The system should be able to do batch processing, thus process large numbers of WAV files (in a folder on a hard disk for example), without needing manipulation from the user
* for this purpose take WAV file audio recordings from the field
* 
*  

## TRAINING the system

This involves setting up a template (or several templates), which is a reference recording of call(s) of the focal bird species. The reference recordings have to be cleverly chosen, so that they are representative for the call types that are expected to be classified in unknown recordings. Several templates can be combined in a template list, making it possible to account for different call types or even different species to detect. However, the R lib monitoR scans a recording sequentially with each template, so the number of templates involved in the classification process heavily determines the amount of time needed to scan all the recordings.

In this example, we focus on very simply structured bird calls. This method is not applicable to structured bird songs and is focussed on only one single bird species. Please do not expect such a system to be able to identify the morning chorus of all the birds at your site . . .

### Workflow

* look for recordings which could be used as references. These should be representative for the expected call types for the focal species at the specific time of the year [for example, we use different template lists for spring and autumn calls of Pygmy Owl]. Good resource is Xenocanto

* Make sure that the recordings are in WAV-format and have exactly the same sample rate as your own recordings you plan to classify ! This involves two steps:

* Convert MP3-files to WAV-files

`library(warbleR)`

`# conversion from MP3 to WAV`

`setwd(Training_dir)`

`# run only once #`

`mp32wav()`

 




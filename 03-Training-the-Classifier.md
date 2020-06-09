## TRAINING the system

This involves setting up a template (or several templates), which is a reference recording of call(s) of the focal bird species. The reference recordings have to be cleverly chosen, so that they are representative for the call types that are expected to be classified in unknown recordings. Several templates can be combined in a template list, making it possible to account for different call types or even different species to detect. However, the R lib monitoR scans a recording sequentially with each template, so the number of templates involved in the classification process heavily determines the amount of time needed to scan all the recordings.

In this example, we focus on very simply structured bird calls. This method is not applicable to structured bird songs and is focussed on only one single bird species. Please do not expect such a system to be able to identify the morning chorus of all the birds at your site . . .

### Workflow

* look for recordings which could be used as references. These should be representative for the expected call types for the focal species at the specific time of the year [for example, we use different template lists for spring and autumn calls of Pygmy Owl]. Good resource is Xenocanto

* Make sure that the recordings are in WAV-format and have exactly the same sample rate as your own recordings you plan to classify ! This involves two steps:

* Convert MP3-files to WAV-files

      library(warbleR)
      Training_dir <- "f:/Lehre/11_SS2020/AutoID_Sperlingskauz/Training"
      # conversion from MP3 to WAV
      setwd(Training_dir)
      # run only once, this converts ALL mp3-files in the working directory to WAV #
      mp32wav()

* resample WAV-files to the correct sample rate (which matches the sample rate of your recordings you want to classify)

      library(bioacoustics)
      # run only once, this resamples the specified WAV-file to the desired sample rate (48kHz in this case) #
      C1 <- readWave(paste(Training_dir,"KS1.wav", sep="/"))
      C1 <- resample(C1, 48000)
      savewav(C1, 48000, filename="KS1.wav")


* build the classifier (= template list)

      # define file path of the three well chosen representative call files
      T1.fp <- file.path(Training_dir, "KS1.wav")
      T2.fp <- file.path(Training_dir, "KS2W.wav")
      T3.fp <- file.path(Training_dir, "TS_KS.wav")
      # make templates one-by-one
      # template no. 1
      Template1 <- makeBinTemplate(T1.fp, amp.cutoff = -32, score.cutoff = 3, t.lim = c(3.5, 9.7), frq.lim = c(0.2, 
       3.3), buffer = 2, name = "t1", wl=2048)

* for the individual templates, much time has to be invested!

1. Find the correct sensitivity depending on the signal-noise-ratio of the recording --> adjust amp.cutoff, until the spurious dots are gone and only the real signal (call of the bird) is visible in the spectrogram

2. Find the correct time window, in which the call of interest (or a sequence of calls) occurs --> adjust t.lim [given in seconds]

3. Find the right frequency window, in which the most distinctive features of the call are situated --> adjust frq.lim [given in kiloHerz]

4. Define a buffer around the call, the buffer zone is ignored by the classifying algorithm (I tend to use 0, 1 or 2 for this setting)

5. Do not forget to change "name" to the correct template name, do not forget to specify the correct file path for the template file [first entry after the bracket]

6. Specify the FFT window. Very important, because this defines the frequency and time resolution of the template --> try out integers of 2 [128, 256, 512, 1024, 2048, 4096, 8192, 16384 . . .]

7. The ID score threshold (score.cutoff) determines whether a detected call event is given to the user or not. So, one strategy could be to keep this score quite low and play with the threshold in the resulting spreadsheet explained in the section "04 Applying the Classifier to unknown WAV files"

7. Do the same tweaking for the two remaining templates

8. Combine the three templates into one template list


        Template2 <- makeBinTemplate(T2.fp, amp.cutoff = -32, score.cutoff = 3, t.lim = c(4.95, 5.75),
                               frq.lim = c(0.3, 3.1), buffer = 1, name = "t2", wl=512)
        Template3 <- makeBinTemplate(T3.fp, amp.cutoff = -22, score.cutoff = 3, t.lim = c(25, 27),
                               frq.lim = c(1, 3.3), buffer = 2, name = "t3", wl=512)
        TemplateCombi <- combineBinTemplates(Template1, Template2, Template3)




* Once you have combined the templates into one template, you can use it to classify recordings with unknown content !


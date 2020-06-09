
## CLASSIFICATION of files with the system

Once you have created a template or template list for your bird call of interest, you can start to use it for classification of unknown recordings 

* for this purpose copy the WAV file audio recordings from the field into the Classification directory
* Run the batch processing function to apply the combined template list to ALL WAV files present in the directory


      Classification_dir <- "g:/00_Audio/AutoID_Sperlingskauz/Rec1"
      Scores <- batchBinMatch(dir.survey= Classification_dir, 
                        ext.survey= "wav", templates= TemplateCombi, parallel = FALSE, show.prog = TRUE, 
                        warn = FALSE)

* the batchBinMatch function has now scanned through all the WAV files and identified call events and calculated an ID score for EVERY call event and every template from the template list. One WAV file can contain tens or hundreds of these call events. The variable "Scores" contains a table with ALL the call events and their ID scores specifically for each template. This is written to your directory as a csv-spreadsheet.
 
      setwd(Classification_dir)
      write.csv2(Scores, file = "Sperlingskauz_Rec1.csv")

* However, sometimes, we are not interested in all the specific call events, but we just want to now whether a recording contains a specific species call. For this purpose we can combine ALL the ID scores of one recording and just take the maximum ID score occuring in one recording. This is then written to an "aggregated" spreadsheet 

      SK_IDscores=aggregate(Scores$score,by=list(Scores$id),FUN=max)
      setwd(Classification_dir)
      write.csv2(SK_IDscores, file = "Sperlingskauz_Rec1_agg.csv")

* the resulting spreadsheet with the aggregated ID scores can now be scanned through manually and searched for large ID scores and those recordings checked by ear !

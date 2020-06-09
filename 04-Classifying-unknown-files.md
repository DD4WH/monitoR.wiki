
## CLASSIFICATION of files with the system

Once you have created a template or template list for your bird call of interest, you can start to use it for classification of unknown recordings 

* for this purpose copy the WAV file audio recordings from the field into the Classification directory
* Run the batch processing function to apply the template list to ALL WAV files present in the directory


      Classification_dir <- "g:/00_Audio/2020 Teichgebiet Guttau/Rec1"
      Scores <- batchBinMatch(dir.survey= Classification_dir, 
                        ext.survey= "wav", templates= TemplateCombi, parallel = FALSE, show.prog = TRUE, 
                        warn = FALSE) 
      setwd(Classification_dir)

      write.csv2(Scores, file = "Kl_Sumpfhuhn_TG_Guttau_Rec1.csv")
      SK_IDscores=aggregate(Scores$score,by=list(Scores$id),FUN=max)
      setwd(Classification_dir)
      write.csv2(SK_IDscores, file = "Kl_Sumpfhuhn__TG_Guttau_Rec1_agg.csv")

* kjghkhg

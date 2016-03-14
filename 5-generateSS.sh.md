This script needs two arguments
* Argument 1 is the organization name. This is the directory name in /Users/yourName/CrosswalksWorkflow/collections e.g. NASA, DataOne
* Argument 2 is the Recommendation tag. This is the tag element's content for the recommendation components desired.

### Current Recommendation Tags and their component spirals:

* ACDD - "ACDD_highlyRecommended,ACDD_recommended,ACDD_suggested"
* CSW - "CSWCoreQueryables,CSWCoreReturnables,CSWAdditionalQueryables"
* DCITE - "DataCite3.1Mandatory,DataCite3.1Recommended,DataCite3.1Optional"
* UMM-C - "UMM-C_Required,UMM-C_HighlyRecommended,UMM-C_Recommended"
* ISO-1 - "ISO-1_Discovery-Mandatory,ISO-1_Discovery-Conditional,ISO-1_Discovery-Optional"
* LTER - "LTER_Identification,LTER_Discovery,LTER_Evaluation"
* FGDC - "FGDC_Mandatory,FGDC_MandatoryIfApplicable"

* The script runs generateSS.py and creates a new file with the output in the organization directory and a file name 
comprised of the organization name followed by an underscore, a recommendation tag followed by an underscore and the string "recommendation.xlsx"

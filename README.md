CANCER DATA ANALYSIS


This project explores the TCGA Pan-Cancer data using PCA and k-NN analysis. 


Required:
R
R packages: ggplot2, class, patchwork
Additional: tools to process .Rmd and knitr
Pandoc


The data was obtained from the TCGA Pan-Cancer data set provided for the Final-Term Assignemnt. 

The data is stored in: 
data/data.csv and data/labels.csv

The data must be downloaded from the final term assignment. However, the data is available online. 

To see the analysis, one can open analysis.Rmd in the main directory. By knitting the .Rmd file, one can recreate the final .html report which will be stored in the main directory. 

The analysis will also provide other exploratory resutls in the /results directory. This includes:
Sample counts, expression categories, k-NN accuracy metrics, confusion matrices, and R session information.

Additionally, figures are stored in the /figures directory. This includes:
Gene-expression scatter plot, PCA plot, box plot, and k-NN raw vs filtered comparison.



Acknowledgements.

I would like to thank my professor, Dr. Bharat Mishra and Neil McAdams for their guidance learning how to perform any substantial analysis. 

A lot of this code was inspired and guided by tutorial 13 presented in related course. 

AI was utilized to troubleshoot errors and as a search engine. AI was also utilized to clarify coding concepts including coding guidance. The code was utimately developed by the student following course guidance.  

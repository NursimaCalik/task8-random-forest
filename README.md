Task 8: Comparing prediction models with ROC curves

1. HTML Report :  https://nursimacalik.github.io/task8-random-forest/ 

2. Project Overview 
This project aims to distinguish between BCR_ABL and NEG subtypes of B-cell acute lymphoblastic leukemia (ALL) using gene expression data and comparing decision tree and random forest models.

3. Dataset
The dataset contains 79 patient samples (42 NEG and 37 BCR_ABL) and expression measurements of 25 genes.

4. Report
The complete analysis, figures, and explanations are available in the R Markdown report and its HTML version. The analysis includes stratified five-fold cross-validation, ROC and precision-recall curves, model comparison at different thresholds, and final test evaluation.

5. Reproducibility
The project includes an renv.lock file to record package dependencies. To reproduce the analysis:

 -Download or clone this repository.
 -Open the RStudio project file.
 -Run renv::restore() in the R Console to install the required packages.
 -Open task8-random-forest.Rmd in RStudio.
 -Click Knit to generate the HTML report.

The analysis also saves the results, tables, and figures in the results folder.
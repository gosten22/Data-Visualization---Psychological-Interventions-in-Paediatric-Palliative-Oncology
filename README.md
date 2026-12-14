# Data Visualization: Psychological Interventions in Paediatric Palliative Oncology 
## Description
The purpose is code provision to visualize data of interest to illustrate specific characteristics for selected studies of psychological interventions in the field of paediatric palliative oncology. 

The aim is to provide additional comprehension of current state in the field through visual narrative. 

The project has been created as an exam for PSY-3035 Programming and Data Visualization for Researchers at UiT The Arctic University of Norway. 

## Project structure
The project includes four code files. Programming language is Python, with author using Visual Studio Code. 

1_overall_riskofbias_countplot_code.ipynb: 
code to create a countplot to illustrate the answer to the question: Is there a difference in overall risk of bias for studies conducted categorized by participant type?

2_five_riskofbias_domains_countplot_code.ipynb:
code to create a countplot to illustrate the answer to the question: What values are the attributed to individual Risk of Bias domains?

3_setting_variation_through_the_years_boxplot_code.ipynb:
code to create a boxplot to illustrate the answer to the question: Do the studies vary across different settings throughout the years? 

4_worldmap_code.ipynb: 
code to create a worldmap to illustrate the answer to the question: Where have the reported studies been conducted?


## Dataset 
### Source
The dataset is based on extracted data from two published systematic reviews, combined into one csv. file named dataset_final.csv. Data has been extracted for studies that focused on paediatric patients with a cancer diagnosis or parents of paediatric patients with a cancer diagnosis. 

[1] Álvarez-Pérez, Y., Duarte-Díaz, A., Rivero-Santana, A., Abrante-Luis, A., Carreras, B., Infante-Ventura, D., Ramos-García, V., Herrera-Ramos, E., Marrero Gómez, J. L., Torres-Castaño, A., & Perestelo-Pérez, L. (2026). Effectiveness of psychological interventions for children eligible for pediatric palliative care: systematic review and meta-analysis. BMC pediatrics, 26(1), 246. https://doi.org/10.1186/s12887-026-06589-w

[2] Álvarez-Pérez, Y., Duarte-Díaz, A., Rivero-Santana, A., Abrante-Luis, A., Carreras, B., Infante-Ventura, D., Ramos-García, V., Torres-Castaño, A., Herrera-Ramos, E., Marrero Gómez, J. L., & Perestelo-Pérez, L. (2026). Effectiveness of psychological interventions for parents of children eligible for paediatric palliative care: a systematic review and meta-analysis. Frontiers in psychology, 17, 1775937. https://doi.org/10.3389/fpsyg.2026.1775937

### List of extracted variables:
-	study [authors of the study]
-	year [year when the study was published]
-	participant [on which population the study focuses; two options are possible: (1) child (2) parent]
-	domain1: random sequence generation (selection bias)
 [three scores are given; -1 = high risk of bias, 0 = uncertain risk, 1 = low risk of bias]
-	domain2: risk of bias due to deviations from the intended interventions
[three scores are given; -1 = high risk of bias, 0 = uncertain risk, 1 = low risk of bias]
-	domain3: risk of bias due to missing outcome data
[three scores are given; -1 = high risk of bias, 0 = uncertain risk, 1 = low risk of bias]
-	domain4: risk of bias in measurement of the outcome
[three scores are given; -1 = high risk of bias, 0 = uncertain risk, 1 = low risk of bias]
-	domain5: risk of bias in selection of reported results
[three scores are given; -1 = high risk of bias, 0 = uncertain risk, 1 = low risk of bias]
-	overall_risk_of_bias
 [three scores are given; -1 = high risk of bias, 0 = uncertain risk, 1 = low risk of bias]
-	intervention [what kind of intervention(s) are applied in the study]
-	setting [in which setting was the study conducted as stated for the study; three options: (1) hospital, (2) hospital and home, (3) home (hospice)]
-	country [country stated in the reference of the study]
-	scales [acronyms of applied scales]
-	number_of_scales [number of scales applied when measuring the outcomes]
-	outcome [names of studied outcomes]
-	number_of_outcomes [number of studied outcomes stated that the study focused on]

## Authorship

The author of the project is Zoja Gostenčnik.

Contributions and collaborations to further understand and consequently improve methodological structure of the studies in the field of paediatric palliative oncology are highly welcomed. Contributions can be made by contacting the author through email: gostencnikzoja@gmail.com. 

In case of citation, this is the recommended form: Gostenčnik, Z. (2026). Data visualization: Psychological Interventions in Paediatric Palliative Oncology. https://github.com/gosten22/Data-Visualization---Psychological-Interventions-in-Paediatric-Palliative-Oncology

## AI statement

Human-created: conceptualization of the data visualization project and research questions, identification of data sources, manual extraction of the data from the articles and creation of the dataset, conceptualization of data visuals and identification of published code writing resources (mentioned in acknowledgments). 
Use of ChatUiT for understanding and learning code debugging. 
The author takes full responsibility for the created work. 

## Acknowledgments 
- The Dryad Team for README.md guideline (https://blog.datadryad.org/2025/09/09/whats-in-a-readme-why-your-readme-matters-and-how-to-create-the-best-one-possible/?gad_source=1&gad_campaignid=23115845260&gbraid=0AAAAAo-wRmcgw5PjK-6MI4jpylJjN0kZy&gclid=Cj0KCQiA2rTYBhDKARIsAG12UamlAzcqu5TNfFm--vHIgZsRCbYnBoArfwo2eU33XmTqWvcrozaIOB0aAmfcEALw_wcB)

- Code Examples (https://seaborn.pydata.org/index.html)

- Code Examples (https://pandas.pydata.org/docs/index.html)

- Pareekshith Katti: Worldmap Plot Code Example
  (https://medium.com/ambee-air-quality-blog/plotting-geographical-data-in-python-e39a6969c48b)

## Motivation

- The dataset was created as a Kaggle competition to attempt to create a model that could predict defaulters using a set of objective features.
- The creators of the competition did not provide where they obtained all this data. It was most likely created by a financial institution or credit scoring company.

 
## Composition

- **Instances:** Each instance represents data about a single borrower as well as whether they defaulted over the past 2 years.
- **Number of Instances:** 150,000 recordss
- **Missing Data:** Almost 34,000 records are either missing the MonthlyIncome or NumberOfDependents (or both)
- **Confidentiality:** The dataset is completely anonymized and doesn't contain any personally identifiable information. 

## Collection process

- **Acquisition Method:** No information was provided in the Kaggle competition as to how the information was collected.
- **Sampling Strategy:** Unknown. It seems the data is a sample of a country's consumer credit data.
- **Time Frame:** Unknown.

## Preprocessing/cleaning/labelling

- **Preprocessing:**
    - Dataset was completely anonymized.
    - Records with missing data were kept.
    - Categorical variables are already numerically encoded.
    - Target variable is 'SeriousDlqin2yrs'
- **Raw Data Availability:** The raw data is not available at all.
 
## Uses

- **Other Uses:**
    - Credit risk modeling
    - Imbalanced classification research
- **Risks & Concerns:**
    - Anonymized features could still reflect socioeconomic pattern that could lead to biased models.
- **Should not be used for:**
    - Making automated credit decisions without further analysis and validation.

## Distribution

- **Distribution:** Distributed freely and publicly via Kaggle. The initial purpose was for a competition. It remains available several years after the end of the competition for educational and research purposes.
- **Copyright/License:** Free to use under Kaggle's standard Terms & Conditions. Not for commercial deployment.

## Maintenance

- The dataset is not being maintained and has not been updated or modified since it was uploaded many years ago.


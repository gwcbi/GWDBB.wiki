### Characterizing microbiome functions and dynamics between breast milk and the infant gut microbiome and metabolome #

## Citation ##
The above study is not published yet.

If you have questions, please direct it to : 

--------------------------------------------

## Contents ##
* [Description](#description)
* [Requirements](#requirements)
* [Load data](#load-data)
* [Data Types](#data-types)
    * [Metadata](#metadata)
    * [Microbial Species](#microbial-species)
    * [Microbial Biosynthetic Gene Clusters](#microbial-biosynthetic-gene-clusters)
    * [Metabolize](#metabolize)


## Description ##

Breast milk is the optimal source of nutrition for infants, and exclusive breastfeeding for the first six months offers numerous health benefits, reducing the risk of obesity, asthma, necrotizing enterocolitis, diabetes, and gastroenteritis. Breast milk not only provides essential nutrients but also supports the development of the infant gut microbiome, which has a significant impact on health. The composition of the breast milk microbiome varies between individuals and influences the infant gut microbiome through vertical transmission of bacteria. Understanding this relationship is particularly important for premature infants who are at a higher risk of complications related to microbiome imbalances. The nutrient content and microbiome composition of breast milk may differ in women who deliver prematurely, and the use of donor milk is recommended when necessary. The impact of pasteurization and freezing on the breast milk microbiome is not well-studied. Studying the breast milk microbiome's effects on the infant gut microbiome requires advanced techniques like shotgun metagenomic sequencing, which provides a comprehensive view of the microbial diversity in breast milk beyond just bacteria. This study aims to explore this relationship in premature infants using shotgun metagenomics and metabolomics, considering associated factors such as demographics and clinical aspects.

![image](https://github.com/gwcbi/GWDBB/assets/126205054/1f05c4b1-9caf-4cca-b728-51aef89e6954)

## Requirements ##

Data are available in the R data package [GWDBB](https://github.com/gwcbi/GWDBB).



## Load Data ##

```
library(GWDBB)
data(breastmilk_microbiome)
data(breastmilk_BGC)
data(infant_microbiome)
data(infant_microbiome)
data(stool_BGC)
```

## Data Types ##

## Metadata ##

### Breastmilk


### Infant Stool

## Microbial Species ##

### Breastmilk

Row name:
Species name

Column name:
Sample information: for example - 32a
32 - sample id
a - visit time point

Cell:
Each cell mean the relative abundance. If we sum up a column, it should be equal to 100.

The tsv file contains all of the individual metaphlan taxanomic profiling results together, we joined all of the tables and combined the each relative abundance information together.


### Infant Stool

Row name:
Species name

Column name:
Sample information: for example - 20d
20 - sample id
d - visit time point (i.e. it could be a, b, c or d)

Cell:
Each cell mean the relative abundance. If we sum up a column, it should be equal to 100.

The tsv file contains all of the individual metaphlan taxanomic profiling results together, we joined all of the tables and combined the each relative abundance information together.


## Microbial Biosynthetic Gene Clusters ##

### Breastmilk

Row name:
For example - “15a_m”:
The numeric number like “15” means the sample id.
The following character like “a,b,c,d” means visit time point.
The last part “-m” means it is breastmilk sample and “_f” means it is from fecal sample.

Column name:
Each column represents one BGC, it contains the the BGC short description, BGC class.

Cell:
Each cell mean the relative abundance. If we sum up a row, it should be equal to 1.

The tsv file contains all of the individual seqSight BGC profiling results together, we joined all of the tables and combined each relative abundance information together.


### Infant Stool

Row name:
For example - “16a_f”:
The numeric number like “15” means the sample id.
The following character like “a,b,c,d” means visit time point.
The last part “-m” means it is breastmilk sample and “_f” means it is from fecal sample.

Column name:
Each column represents one BGC, it contains the the BGC short description, BGC class.

Cell:
Each cell mean the relative abundance. If we sum up a row, it should be equal to 1.

The tsv file contains all of the individual seqSight BGC profiling results together, we joined all of the tables and combined each relative abundance information together.


## Metabolize ##

### Infant Stool



Row name:
For example - “16a_f”:

The numeric number like “16” means the sample id.

The following character like “a,b,c,d” means visit time point.

The last part “-m” means it is breastmilk sample and “_f” means it is from fecal sample.

Column name:

Each column represents one BGC, it contains the the BGC short description, BGC class.

Cell:
Each cell mean the relative abundance. If we sum up a row, it should be equal to 1.

The tsv file contains all of the individual seqSight BGC profiling results together, we joined all of the tables and combined each relative abundance information together.

### Breastmilk BGC Data

Row name: For example - “15a_m”:

The numeric number like “15” means the sample id.

The following character like “a,b,c,d” means visit time point.

The last part “-m” means it is breastmilk sample and “_f” means it is from fecal sample.

Column name: Each column represents one BGC, it contains the the BGC short description, BGC class.

Cell: Each cell mean the relative abundance. If we sum up a row, it should be equal to 1.

The tsv file contains all of the individual seqSight BGC profiling results together, we joined all of the tables and combined each relative abundance information together.

### Breastmilk Infant Microbiome Data

Row name: Species name

Column name: Sample information: for example - 20d

20 - sample id

d - visit time point (i.e. it could be a, b, c or d)

Cell: Each cell mean the relative abundance. If we sum up a column, it should be equal to 100.

The tsv file contains all of the individual metaphlan taxanomic profiling results together, we joined all of the tables and combined the each relative abundance information together.

### Breastmilk Microbiome Data

Row name: Species name

Column name: Sample information: for example - 32a 32 - sample id a - visit time point

Cell: Each cell mean the relative abundance. If we sum up a column, it should be equal to 100.

The tsv file contains all of the individual metaphlan taxanomic profiling results together, we joined all of the tables and combined the each relative abundance information together.




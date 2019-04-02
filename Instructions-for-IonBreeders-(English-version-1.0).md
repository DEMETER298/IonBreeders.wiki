# IonBreeders version 1.0
Genotyping and genomic selection plugins for the Ion Torrent NGS platform.





# 1. Installation Instructions

## Download plugins
 
The three plugins of IonBreeders are provided as a zipped package containing files from the Latest Release project page on Github. 

The file name will be of the format IonBreeders_ABH.zip, IonBreeders_Imputation.zip and IonBreeders_GenomicSelection.zip.

## Install

Automatic installation from the Torrent Browser Plugin

Follow these steps for automatic installation of a plugin from the Torrent Browser:
1.	In your Torrent Browser, click the gear menu (near the top right) and select Plugins

![1](https://user-images.githubusercontent.com/40309394/54818632-14aee380-4cdd-11e9-845c-7c7d8ac95a1f.png)
  
2.	In the Plugins tab, click the **`Install or Upgrade Plugin`** button: 

![2](https://user-images.githubusercontent.com/40309394/54819228-8fc4c980-4cde-11e9-92ba-1d4b64e70e64.png) 

3.	In the **`Install or Upgrade Plugin`** tab, select downloaded zip file, and click **`Upload and Install`**.  
 
![3](https://user-images.githubusercontent.com/40309394/54819317-e29e8100-4cde-11e9-91a8-3873b1263a93.png)



# 2. Plugin manuals

## 2.1 ABH plugin

### 2-1-1 Function

(1) Output of specified sample data: only the data of the target sample selected on this plugin setting screen are extracted from the samples at the corresponding sequencing run.

(2) Collation with genotypes of parents: the genotype of each sample is compared with those of its parents and is expressed as father-derived homozygous (A), maternal-derived homozygous (B), hetero (H), or missing (-).

(3) Collation with genotypes of the reference genome: the genotype of each sample is compared with a specified reference genome in VariantCaller and is expressed as reference-type homozygous (A), variant homozygous (B), hetero (H), and missing (-).

(4) Conversion of file format: The following three kinds of files are output.

1. Correspondence table of barcodes and sample names 

2. CSV file with markers as rows and samples as columns

3. CSV file with markers as columns and samples as rows

4. R/qtl package input file (only ABH output)


### 2-1-2 Input file
Prepare the genotype data of the parents as a tab-delimited text file (save as .txt) in the following format. The chromosome name and physical location must match those of the reference and HotSpot (save as .vcf) used in the VariantCaller plugin.

![genotype_mother](https://user-images.githubusercontent.com/40309394/54862344-d406a700-4d7c-11e9-9f5a-72aaae15a94b.png) mother genotype (mother_input.txt)

![genotype_father](https://user-images.githubusercontent.com/40309394/54862345-d6690100-4d7c-11e9-9f32-83b076fd7dd9.png) father genotype (father_input.txt)

![hotspot_example](https://user-images.githubusercontent.com/40309394/54862343-d10bb680-4d7c-11e9-95ab-408985079718.png)
 HotSpot file for VariantCaller plugin (Hotspot.vcf)





### 2-1-3 Execution:

(1) Execute the VairantCaller plugin with the HotSpot specified on the corresponding run report.



(2) When the VariantCaller plugin is completed, record the serial number (arrow).


　　　　　![5](https://user-images.githubusercontent.com/40309394/54862394-660eaf80-4d7d-11e9-837d-cdcaae078024.png)
 

(3) Click the **`Select Plugins To Run`** button on the top of the Torrent Browser report screen.

　　　　![6](https://user-images.githubusercontent.com/40309394/54862396-68710980-4d7d-11e9-8b1c-60a429933818.png)

(4) From the list of plugins, click **IonBreeders_ABH**.

![image](https://user-images.githubusercontent.com/40309394/54862504-6f991700-4d7f-11e9-9eb3-f1562a19bcc6.png)

(5) Set each item on the screen as follows:

`Samples`: A list of barcode names and sample names of the samples analyzed in the run is displayed.

`Selected`: A list of the selected barcode and sample names is displayed. Select a line in the Samples column and click the `add sample` button to add a new sample.

`VariantCaller ID`: Enter the serial number of the VariantCaller plugin execution result confirmed in (2) above.

`No parent genotype available`: Select if you do not have parent genotype data. Reference-based genotype is output in its place.

`Select father genotype file`: Select the father genotype file.

`Select mother genotype file`: Select the mother's genotype file.

`Output file name prefix`: Enter the desired file name.










(6) Output contents
When execution is completed, the following items are displayed on the screen.

* The output when parent data is input (ABH format) appears as shown below.

![7](https://user-images.githubusercontent.com/40309394/54862520-a8d18700-4d7f-11e9-877e-2e395f9d8e12.png)

`ABH (markers in rows/samples in columns)`: the CSV output file can be opened in Excel as shown below.
 
![image](https://user-images.githubusercontent.com/40309394/54862533-e9c99b80-4d7f-11e9-926e-8f196be97898.png)

`ABH (R/qtl)`: the CSV output file can be opened in Excel as shown below.

![image](https://user-images.githubusercontent.com/40309394/54862544-082f9700-4d80-11e9-9b20-6c7026f80093.png)

The letters are removed from sample name so that each sample is identified only by unique numbers. 




* The output when no parent data are input (reference-based format) appears as shown below:
 
![8](https://user-images.githubusercontent.com/40309394/54862569-36ad7200-4d80-11e9-9937-86d75bb0e417.png)

The ABH (markers in rows/samples in columns) output file can be opened in Excel as shown below.

![image](https://user-images.githubusercontent.com/40309394/54862581-580e5e00-4d80-11e9-9360-fbd3faac9610.png)

The genotype is expressed as reference-type homozygous (Absent), variant homozygous (Homozygous), hetero (Heterozygous), and missing (Nocall).

 If there are two variants at the same site, variant 1 represent Homozygous_1 and variant 2 represent Homozygous_2. Mixed_1_2 indicates that two types of variants were detected in the same position. 

NoCall_0 indicated that no reads were aligned at the site. 

NoCall_X indicate that despite aligning X reads at the site, no variant could be detected.
 



## 2-2 IMPUTATION plugin

### 2-2-1 Function

(1)	Remove non-informative markers, including markers with high missing rates, segregation-distorted markers, and integration of linked markers.

(2)	Remove hetero outputs derived from mis-mapping.

(3)	Impute missing genotypes using neighboring genotypes and the genetic distance of each marker.

(4)	Output the image of the genotype before and after imputation.

### 2-2-2 Input file

(1)	Prepare the genotype data of each sample in CSV format as follows; alternatively, the CSV 
output file (ABH R/qtl) of the ABH plugin can be used.
 
(2)	Prepare the genetic distance as a tab-delimited text file in the following format. 
The genetic distance can be an estimated value.
 

### 2-2-3 Execution

(1)	From the list of plugins, click IonBreeders_Imputation.

(2)	Set each item on the screen a shown below.

![image](https://user-images.githubusercontent.com/40309394/54862886-68283c80-4d84-11e9-90c5-c57cb4c92167.png)
 
* Exclude markers with a uniform genotype for all samples.

* Exclude markers with a genotyping rate < X% (Enter a value between 0 to 100 as X) 

* Exclude samples with less than X% of markers genotyped (Enter a value between 0 and 100 as X)

* If more than X% of samples were genotyped, remove the perfectly correlated markers retaining one representative (enter a value between 0 and 100 as X; the default is 70%).

* Exclude markers showing a distorted segregation rate with a p-value lower than X (enter a value between 0.0 and 1.0 as X; the default is 0.0000000001).

* Exclude markers with a ratio of Hetero calls greater than X% (enter a value between 0 and 100 as X; the default is 50%).
Impute the genotype based on the selected genetic distance method among four options: imp, argmax, maxmarginal ,or no_dbl_XO (see below for detailed descriptions). 

*  `2nd imputation` can only be selected when maxmarginal is selected as the genetic distance method. Remove suspicious genotypes by maxmarginal and impute the genotype by argmax. Note that this method is only appropriate for practical breeding purposes and is not recommended for research use.

* `Output of genotype image` : An image of the genotype before and after imputation is output.
Output file name prefix: Enter the desired file name.

**Imputation methods:**

`imp`: a single random imputation is performed using sim.geno.

`argmax`: for each individual, the most probable sequence of genotypes is determined given the observed data (via argmax.geno).

`maxmarginal`: the conditional genotype probabilities are calculated with calc.genoprob, and the most probable genotype is determined for each marker. This is taken as the imputed genotype if the probability is greater than min.prob; otherwise it is considered as a missing genotype.

`no_dbl_XO`: non-recombinant intervals are filled in; recombinant intervals are left missing.
(ex: A---A---H---H---A → AAAAA---HHHHH---A).




(3)	Output contents

When execution is completed, the following items are displayed on the screen.
 
![image](https://user-images.githubusercontent.com/40309394/54862934-395e9600-4d85-11e9-877f-e940bf2720f9.png)

`genotype data before excluding perfectly correlated markers`: Genotype file entered in the plugin screen.

`input file`: Genotype file with perfectly lined markers removed.

`output genotype (R/qtl)`: Genotype data for R/qtl format.

`output genotype (Antmap)`: Genotype data for Antmap format.

`output genotype list (MAPMAKER)`: List of marker names

`marker names for MAPMAKER`: Genotype data for MapMaker format. Owing to the limit of the number of characters in MapMaker, the marker name is converted to AMPXXXX format from AMP0001.

`genotype image`: Image file of the genotype before and after imputation is output.

`output sample list`: List of sample names

## 2-3 GENOMIC SELECTION plugin
### 2-3-1 Function
(1)	Remove non-informative markers such as those with high missing rates and low allele frequencies. Missing genotype are input as the mean value of each marker.

(2)	Predict genetic values from the genotype data by constructing a GS model from the phenotyped and genotyped training population.

2-3-2 Input files
Prepare the genotype data of the training population and prediction target sample in CSV format as follows:

![image](https://user-images.githubusercontent.com/40309394/54862816-71fd7000-4d83-11e9-984d-ea21514f11e7.png)AA/AB/BB format (IMPUTATION output)   
  
![image](https://user-images.githubusercontent.com/40309394/54862819-7aee4180-4d83-11e9-938d-cd5c589c781f.png)A/B/H format 
      


Prepare the phenotypic data of the training sample as a CSV file in the following format:
 
![image](https://user-images.githubusercontent.com/40309394/54862840-dae4e800-4d83-11e9-993a-5d2cd9487b20.png)



3.	Execution:

(1)	From the list of plugins, click IonBreeders_GenomicSelection.

(2)	Set each item on the screen as shown below.

![19](https://user-images.githubusercontent.com/40309394/54862789-0c10e880-4d83-11e9-936f-5eef2a78a383.png)

`Add text at the beginning of the sample name`: Add the sample name before the sample number.	

`Upper limit of fraction of missing data per marker`: Enter a value between 0.0 and 1.0; the default in 0.2.

`Lower limit of minor allele frequency per marker`: Enter a value between 0.0 and 1.0; the default is 0.

`Phenotype`: Select the phenotype from the Available Phenotype column.	

`GS Method`: Select the method among the options RR-BLUP(GBLUP), RKHS(Gaussian Kernel), LASSO, Linear Model, and Linear Model with Interaction (see description of each method below).

`Genotype input format`: Select the input file format from A/B/H or AA/AB/BB; default = AA/AB/BB:IMPUTATION output format.

`Training data (genotype)`: Select the genotype file for training (CSV format).	

`Training data (phenotype)`: Select the phenotype file for training (CSV format).		

`Genotype data for prediction`: Select the genotype file for prediction (CSV format).

`Add text at the beginning of the output file name`: Enter the desired file name.

(3)	Output
When execution is completed, the following items are displayed on the screen.

![20](https://user-images.githubusercontent.com/40309394/54862758-b2a8b980-4d82-11e9-8ba1-0bad5a15b6b6.png)
 
input files

`training_genotype.csv`: input training genotype file

`phenotype_training.csv`: input training phenotype file

`target_genotype.csv`: input genotype file for genetic prediction

`Training data (phenotype, tab-delimited)`: list of phenotypes of the training data.

[Results] 

`rice_rootpheno_1_out.csv`: output predicted value (CSV file) shown below.
 
![image](https://user-images.githubusercontent.com/40309394/54862745-77a68600-4d82-11e9-90a3-5431d575dfbf.png)

**GS METHODS**

`RR-BLUP`:
We recommend this method when the trait is controlled by several QTLs with additive effects.

`RKHS`:
We recommend this method when the trait is controlled by several QTLs with additive and non-additive (e.g., epistatic) effects.

`LASSO`: We recommend this method when the trait is controlled by only a few or a small number of QTLs with additive effects.

`LM`: We recommend this method when the trait is controlled by a small number of KNOWN QTLs with additive effects.

`LM with Interaction`:
We recommend this method when the trait is controlled by a small number of known QTLs with interaction effects.

(4)	Output contents

When execution is completed, the following items are displayed on the screen.
 
![image](https://user-images.githubusercontent.com/40309394/54862697-d7506180-4d81-11e9-94f9-f2fbdd9164d0.png)


***

# Contact
Eri Ogiso-Tanaka, Ph.D. demeter@affrc.go.jp

Institute of Crop Science / National Agriculture and Food Research Organization
2-1-2, Kannondai, Tsukuba, Ibaraki 305-8518, Japan

# Version
Version 1.0

# Citing IonBreeders
Ogiso-Tanaka E, Yabe S and Tanaka T (2019) 

**IonBreeders: semi-automated bioinformatics plugins toward genomics-assisted breeding.**

# License
NARO NON-COMMERCIAL LICENSE AGREEMENT Version 1.0

This license is for 'Non-Commercial' use of software for IonBreeders.

1. Scientific use of IonBreeders is permitted free of charge.
2. Modification of IonBreeders is only permitted to the person of downloaded and his colleagues.
3. The National Agriculture and Food Research Organization (hereinafter referred to as NARO) does not guarantee that defects, errors or malfunction will not occur with respect to IonBreeders.
4. NARO shall not be responsible or liable for any damage or loss caused or be alleged to be caused, directly or indirectly, by the download and use of IonBreeders.
5. NARO shall not be obligated to correct or repair the program regardless of the extent, even if there are any defects of malfunctions in IonBreeders.
6. The copyright and all other rights of IonBreeders belong to NARO.
7. Selling, renting, re-use of license, or use for business purposes etc. of IonBreeders shall not be allowed. For commercial use, license of commercial use is required. Inquiries for such commercial license are directed to demeter@affrc.go.jp.
8. The IonBreeders may be changed, or the distribution maybe canceled without advance notification.
9. In case the result obtained using IonBreeders in used for publication in academic journals etc., please refer the publication of IonBreeders and/or acknowledge the use of IonBreeders in the publication.


Copyright (C) 2019 [National Agriculture and Food Research Organization](https://www.naro.affrc.go.jp/english/index.html). All rights reserved.

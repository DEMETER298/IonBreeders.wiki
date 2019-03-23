# IonBreeders version 1.0
IonTorrentのTorrentSuite上で解析できるジェノタイピングとゲノム選抜のためのプラグインです。

# 1. インストールの仕方

## プラグインのダウンロード
 
IonBreedersは3つのプラグインからできています。このプラグインは圧縮ファイル(zip形式)で、Githumの最新のproject pateからダウンロードすることができます。

圧縮ファイル名はそれぞれ、IonBreeders_ABH.zip、 IonBreeders_Imputation.zip、 IonBreeders_GenomicSelection.zipの３つです。


## インストール

Torrentブラウザのプラグインページから自動でインストールします

Torrentブラウザからプラグインを自動でインストールするステップを以下に示します。


1.	Torrent Browserの右上にある歯車をクリックしてください

![1](https://user-images.githubusercontent.com/40309394/54818632-14aee380-4cdd-11e9-845c-7c7d8ac95a1f.png)
  
2.	Pluginタブの中にある **`Install or Upgrade Plugin`** ボタンをクリックしてください

![2](https://user-images.githubusercontent.com/40309394/54819228-8fc4c980-4cde-11e9-92ba-1d4b64e70e64.png) 

3.	 **`Install or Upgrade Plugin`** タブ内のSelect Fileをクリックしてダウンロードしたzipファイルを指定し **`Upload and Install`**をクリックしてください。
 
![3](https://user-images.githubusercontent.com/40309394/54819317-e29e8100-4cde-11e9-91a8-3873b1263a93.png)



# 2. プラグインマニュアル

## 2.1 ABH プラグイン

### 2-1-1 機能

(1) 指定したサンプルの遺伝子型を出力します。1ランのシーケンス結果からサンプルを選ぶことが可能です。

(2) 両親の遺伝子型を入力することで、父親由来のホモ型 (A), 母親由来のホモ型 (B), ヘテロ型 (H),　欠測もしくはリードが無いもしくはリード数不足 (-)として結果を出力することができます.

(3) 参照配列の遺伝子型との違いを、参照配列のホモ型 (A),　多型のホモ型 (B), ヘテロ型 (H), and 欠測もしくはリードが無いもしくはリード数不足 (-).

(4) 遺伝子型ファイルのフォーマット変換: 以下の種類の形式に対応しています。

1. バーコードとサンプル名の対応(Excelで開くことができます）

2. マーカー名が行、サンプル名が列のcsvファイルを出力します。(Excelで開くことができます）

3. マーカー名が列、サンプル名が行のcsvファイルを出力します。(Excelで開くことができます）

4. R/qtlの入力形式のcsvファイルを出力します。 (両親の遺伝子型情報が与えられた場合のABH出力時のみ出力されます)


### 2-1-2 入力ファイル
以下に示すように、タブ区切りのテキスト形式で遺伝子型情報(マーカー情報)を準備してください。遺伝子型情報の多型は、多型検出プラグイン(VariantCallerプラグイン)で使用したHotSpotファイル(.vcf)に指定された多型情報（染色体番号および位置情報）と一致している必要があります。

![genotype_mother](https://user-images.githubusercontent.com/40309394/54862344-d406a700-4d7c-11e9-9f5a-72aaae15a94b.png) 母親の遺伝子型ファイルの例 (mother_input.txt)

![genotype_father](https://user-images.githubusercontent.com/40309394/54862345-d6690100-4d7c-11e9-9f32-83b076fd7dd9.png) 父親の遺伝子型ファイルの例 (father_input.txt)

![hotspot_example](https://user-images.githubusercontent.com/40309394/54862343-d10bb680-4d7c-11e9-95ab-408985079718.png)
VariantCallerプラグインで指定したHospotファイルの例 (Hotspot.vcf)





### 2-1-3 IonBreeders ABHプラグインの実行

(1) あらかじめVairantCallerプラグインを用いて、ターゲットとなる多型サイト（HotSpotで指定）の多型解析を実行します。

(2) VariantCallerプラグインの実行が完了したら、解析結果に表示されるシリアル番号を記録してください.

　　　　　![5](https://user-images.githubusercontent.com/40309394/54862394-660eaf80-4d7d-11e9-837d-cdcaae078024.png)
 
(3)  Torrentブラウザの上部にある`Select Plugins To Run` ボタンをクリックしてください。

　　　　![6](https://user-images.githubusercontent.com/40309394/54862396-68710980-4d7d-11e9-8b1c-60a429933818.png)

(4) プラグインのリストから `IonBreeders_ABH`を選んでクリックしてください。

![image](https://user-images.githubusercontent.com/40309394/54862504-6f991700-4d7f-11e9-9eb3-f1562a19bcc6.png)

(5) 解析画面から以下の項目を設定してください

`Samples`:VariantCaller(シリアル番号により指定した結果)で解析したサンプル名とバーコード名が表示されます。

`Selected`: 遺伝子型を出力したいサンプルをSamplesから選び`add sample`ボタンをクリックすることで指定します。

`VariantCaller ID`: 遺伝子型を出力したいVariantCallerプラグインによる多型解析結果のシリアル番号を入力します。シリアル番号については(2)を参照のこと。

`No parent genotype available`: 両親の遺伝子型の情報が無い場合や、参照配列との比較を目的とする場合に指定することで、参照配列を元に遺伝子型を出力します。

`Select father genotype file`: 父親の遺伝子型ファイルを指定します。

`Select mother genotype file`: 母親の遺伝子型ファイルを指定します。

`Output file name prefix`: 出力するファイルの名前を指定します。



(6) 出力ファイルの内容
実行が完了すると、以下の項目が画面に出力されます。

* ABH形式による出力

![7](https://user-images.githubusercontent.com/40309394/54862520-a8d18700-4d7f-11e9-877e-2e395f9d8e12.png)

`list of barcode/sample used` : バーコードとサンプル名の対応(Excelで開くことができます）

`ABH (markers in rows/samples in columns)`: マーカー名が行、サンプル名が列のcsvファイルを出力します。(Excelで開くことができます）

`ABH (markers in columns/samples in rows)`: マーカー名が列、サンプル名が行のcsvファイルを出力します。(Excelで開くことができます）
 
![image](https://user-images.githubusercontent.com/40309394/54862533-e9c99b80-4d7f-11e9-926e-8f196be97898.png)

`ABH (R/qtl)`: R/qtlの入力形式のcsvファイルを出力します。 (両親の遺伝子型情報が与えられた場合のABH出力時のみ出力されます)

![image](https://user-images.githubusercontent.com/40309394/54862544-082f9700-4d80-11e9-9b20-6c7026f80093.png)

サンプル名は元のサンプル名の固有の数値部分のみで出力されます。　



* 参照配列を元にした出力
 
![8](https://user-images.githubusercontent.com/40309394/54862569-36ad7200-4d80-11e9-9937-86d75bb0e417.png)

`list of barcode/sample used` : バーコードとサンプル名の対応(Excelで開くことができます）

`ABH (markers in rows/samples in columns)`: マーカー名が行、サンプル名が列のcsvファイルを出力します。(Excelで開くことができます）

`ABH (markers in columns/samples in rows)`: マーカー名が列、サンプル名が行のcsvファイルを出力します。(Excelで開くことができます）

![image](https://user-images.githubusercontent.com/40309394/54862581-580e5e00-4d80-11e9-9360-fbd3faac9610.png)

遺伝子型が参照配列と同じでホモ型 (Absent), ホモ多型(Homozygous), ヘテロ型(Heterozygous), and 欠失 (Nocall)として出力されます。

多数の同じサイトに複数の多型が存在する場合 一つ目の多型型のホモ型である場合：Homozygous_1、二つ目の多型型のホモ型である場合： Homozygous_2. 多型１と多型２のヘテロ型である場合：Mixed_1_2　として表示されます。
＊本当に複数の多型が存在している場合だけでなく、多型の判定が難しいサイトでよく見られるため、多型の判断が難しいサイトについてはIGVによる目視チェックをおすすめします。

NoCall_0 はそのサイトにリードがマップされていないことを示しています。

NoCall_X はX本のリードがマップされていますが、多型が検出されていないことを示しています。多型検出のパラメーターで多型検出に必要なリード数を10とした場合。10未満のリード数では多型は検出されません。また多型検出が難しい場合（ホモポリマーなど）はリード数が十分あってもNoCallになる場合があります。
 



## 2-2 IMPUTATIONプラグイン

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

Add text at the beginning of the sample name: Add the sample name before the sample number.	

Upper limit of fraction of missing data per marker: Enter a value between 0.0 and 1.0; the default in 0.2.

Lower limit of minor allele frequency per marker: Enter a value between 0.0 and 1.0; the default is 0.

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

### Citation for IonBreeders

Ogiso-Tanaka E, Yabe S and Tanaka T (2019) 

**IonBreeders: semi-automated bioinformatics plugins toward genomics-assisted breeding.**



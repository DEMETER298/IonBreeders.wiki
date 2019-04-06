# IonBreeders version 1.0
IonTorrentのTorrentSuite上で動作するジェノタイピングとゲノム選抜のためのプラグインです。

# 1. インストールの仕方

## プラグインのダウンロード
 
IonBreedersは3つのプラグインからできています。このプラグインは圧縮ファイル(zip形式)で、Githubの最新のCodeページからダウンロードすることができます。

ダンロードに必要なファイル名それぞれ、IonBreeders_ABH.zip、 IonBreeders_Imputation.zip、 IonBreeders_GenomicSelection.zipの３つです。


## インストール

ダウンロードしたzipファイルを指定することで、Torrentブラウザのプラグインページからインストールすることができます。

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

(3) 参照配列の遺伝子型との違いを、参照配列のホモ型 (A),　多型のホモ型 (B), ヘテロ型 (H), 欠測もしくはリードが無いもしくはリード数不足 (-)として結果を出力することができます.

(4) 遺伝子型ファイルのフォーマット変換: 以下の種類の形式に対応しています。

1. バーコードとサンプル名の対応(Excelで開くことができます）

2. マーカー名が行、サンプル名が列のcsvファイルを出力します。(Excelで開くことができます）

3. マーカー名が列、サンプル名が行のcsvファイルを出力します。(Excelで開くことができます）

4. R/qtlで読み込むことのできる形式のcsvファイルを出力します。 (両親の遺伝子型情報が与えられた場合のみ出力されます)


### 2-1-2 入力ファイル
以下に示すように、タブ区切りのテキスト形式で遺伝子型情報(マーカー情報)を準備してください。遺伝子型情報の多型は、多型検出プラグイン(VariantCallerプラグイン)で使用したHotSpotファイル(.vcf)に指定された多型情報（染色体番号および位置情報）と一致している必要があります。

染色体もしくはScaffold番号、物理位置、任意のマーカー名、リファレンスの塩基、母親もしくは父親の塩基配列をタブ区切りで以下のように作成します。

＊母親および父親で指定するマーカーは、Hotspotファイルで指定されたマーカーである必要があります。

![genotype_mother](https://user-images.githubusercontent.com/40309394/54862344-d406a700-4d7c-11e9-9f5a-72aaae15a94b.png) 母親の遺伝子型ファイルの例 (mother_input.txt)

![genotype_father](https://user-images.githubusercontent.com/40309394/54862345-d6690100-4d7c-11e9-9f32-83b076fd7dd9.png) 父親の遺伝子型ファイルの例 (father_input.txt)

VariantCallerプラグインで指定するHotspotファイルは、染色体もしくはScaffold番号、物理位置、任意のマーカー名、リファレンスの塩基、変異型の塩基をタブ区切りで以下のように作成します。同じポジションに複数の変異がある場合（多塩基置換:MNP)は、マーカー名が重複しないように複数の行に分けて多型を記載してください。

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

### 2-2-1 機能

(1)	欠測率の高いマーカー、分離比が歪んだマーカーおよび完全連鎖マーカーを除きます。

(2)	ミスマップが原因と考えられるヘテロ率の高いマーカーを除きます。

(3)	各マーカーの遺伝距離に基づいて欠測遺伝子型を補完します。

(4)	欠測を補完する前と後の遺伝子型のイメージ図を出力します。

### 2-2-2 入力ファイル

(1)	CSV形式で遺伝子型ファイルを準備してください。ABHプラグインの出力ファイルはR/qtlの入力ファイルとして使用することができます。
 
(2)	タブ区切りテキストファイルで遺伝子型ファイルを準備してください。遺伝距離は推定値でも構いません。
 

### 2-2-3 実行

(1)	プラグインリストから IonBreeders_Imputationをクリックしてください。

(2)	以下の解析画面が表示されます。設定する内容は以下の通りです。

![image](https://user-images.githubusercontent.com/40309394/54862886-68283c80-4d84-11e9-90c5-c57cb4c92167.png)
 
* Exclude markers with a uniform genotype for all samples：全てのサンプルで同じ遺伝子型のマーカーを除きます。

* Exclude markers with a genotyping rate < X% ： ジェノタイピング率がX％以下のマーカーを除きます (0から100の値を入力します) 。

* Exclude samples with less than X% of markers genotyped ： ジェノタイピングできたマーカー数の比がX％以下のサンプルを除きます (0から100の値を入力します) 。

* If more than X% of samples were genotyped, remove the perfectly correlated markers retaining one representative　： ジェノタイピング率がX以上のマーカーについて、完全連鎖マーカーを１つに集約します。ジェノタイピング率がもっとも高いマーカーが残ります (0から100の値を入力します。デフォルト値は70％です) 。

* Exclude markers showing a distorted segregation rate with a p-value lower than X ： p値がX以下の分離比が歪んだマーカーを除きます。 (0から1の値を入力します。 デフォルト値は 0.0000000001です。).

* Exclude markers with a ratio of Hetero calls greater than X% ： ヘテロ率がX％以上のマーカーを除きます。  (0から100の値を入力します。デフォルト値は50％です) 。

Impute the genotype based on the selected genetic distance method among four options:
遺伝距離に基づいて欠測遺伝子型の補完を行います。imp、 argmax、 maxmarginal、 no_dbl_XO の４つの手法から選んでください。 (各方法については以下の説明をご覧ください). 

*  `2nd imputation` ：2回目の補完を実行します。 maxmarginalを選択した場合のみ選ぶことができます。maxmarginalによりミスジェノタイプを除いた後にargaxによる補完を行います。この方法は実用育種で利用することを想定しており、研究目的では使用しないでください。

* `Output of genotype image` : 遺伝子型の補完前と後の遺伝子型をイメージ図で出力します。
Output file name prefix: 出力ファイル名を入力してください。

**Imputationの各手法について**

`imp`: 単一ランダム補完(single random imputation)を実行します。隠れマルコフモデルを使用して与えられた遺伝子型から遺伝子型を模倣した結果を用いています。出力される結果に欠測はありません。

`argmax`: 遺伝子型から各個体について最も可能性の高い遺伝子型を補完する。(複数箇所のマーカー情報を使用、Viterbiアルゴリズムを使用) 出力される結果に欠測はありません。

`maxmarginal`: 各マーカー遺伝子型の確率はcalc.genoprobで計算され、最も確からしい遺伝子型が決定されます。遺伝子型が間違いであると判定されたマーカーは欠測(-)になります。

`no_dbl_XO`: 組み換えの無いマーカー間の欠測を同じ遺伝子型で埋めます。マーカー間に組み換えがある場所は欠測のまま残ります。
(例: A---A---H---H---A → AAAAA---HHHHH---A).


**遺伝子型の補完についての注意**

この機能は欠測値を持つ個体を削除せずにマーカー回帰によってラフなゲノムスキャンを実行します。
信頼性が低いことに注意してください。

使用する際には、欠測の多い個体を排除してから実行してください。




(3)	出力内容

実行が完了すると以下の項目が画面に表示されます。
 
![image](https://user-images.githubusercontent.com/40309394/54862934-395e9600-4d85-11e9-877f-e940bf2720f9.png)

`genotype data before excluding perfectly correlated markers`: 入力した遺伝子型ファイルが表示されます。

`input file`: 完全連鎖マーカーが除去された遺伝子型ファイルが表示されます。

`output genotype (R/qtl)`:  R/qtl形式の遺伝子型ファイル (.csv)

`output genotype (Antmap)`: Antmap形式の遺伝子型ファイル (.raw)

`output genotype list (MAPMAKER)`: マーカー名の対応表 (MAPMAKER用)

`marker names for MAPMAKER`: MapMerに対応した形式の遺伝子型ファイル(.raw)。MapMakerではマーカー名の文字数に制限があるため、マーカー名をAMP00Xという名前に変換して出力します。マーカー名の対応は`output genotype list (MAPMAKER)`を参照ください。

`genotype image`: 遺伝子型を補完する前と後の遺伝子型イメージ図を出力します。

`output sample list`: サンプル名のリスト

## 2-3 GENOMIC SELECTION プラグイン
### 2-3-1 機能
(1)	欠測率の高いマーカーや低頻度アリルを除き、欠測値には平均値を代入します。

(2)	トレーニング集団の表現型と遺伝子型からGSモデルを構築し、遺伝子型からgenetic valueを予測します。

2-3-2 入力ファイル
トレーニング集団と表現型を予測したいターゲットサンプルの遺伝子型を以下の形式(.csv)で入力します:

![image](https://user-images.githubusercontent.com/40309394/54862816-71fd7000-4d83-11e9-984d-ea21514f11e7.png)AA/AB/BB 形式 (IMPUTATIONプラグインの出力ファイル)   
  
![image](https://user-images.githubusercontent.com/40309394/54862819-7aee4180-4d83-11e9-938d-cd5c589c781f.png)A/B/H 形式 
      

トレーニング集団の表現型値を以下の形式(.csv)で入力します:
 
![image](https://user-images.githubusercontent.com/40309394/54862840-dae4e800-4d83-11e9-993a-5d2cd9487b20.png)



3.	実行

(1)	プラグインのリストから IonBreeders_GenomicSelection をクリックします。

(2)	以下の解析画面の各項目の条件を設定します。

![19](https://user-images.githubusercontent.com/40309394/54862789-0c10e880-4d83-11e9-936f-5eef2a78a383.png)

* `Add text at the beginning of the sample name`: サンプル番号の前に付加するサンプル名を入力してください (RIL-と入力した場合、　1 -> RIL-1となります。)	

* `Upper limit of fraction of missing data per marker`:  欠測率がX以上のマーカーを除きます。0から1の値を入力してください。デフォルト値は0.2です。

* `Lower limit of minor allele frequency per marker`: アリル頻度がx以下のマーカーを除きます。0から1の値を入力してください。デフォルト値は0です。

* `Phenotype`:  `Available Phenotypes` から予測したい表現型を選択してください。	

**GS Method:**

使用用する手法を以下の5つから選択してください。(各手法については下記説明をご覧ください).

* `Genotype input format`: 遺伝子型の入力形式を A/B/H もしくは AA/AB/BBから選んでください。デフォルトは AA/AB/BB（IMPUTATIONの出力形式）です。

* `Training data (genotype)`: トレーニング用の遺伝子型ファイルを入力してください (CSV形式)。

* `Training data (phenotype)`: トレーニング用の表現型ファイルを入力してください (CSV形式)。		

* `Genotype data for prediction`: 予測に用いる遺伝子型ファイルを入力してください (CSV形式)。	

* `Add text at the beginning of the output file name`: 出力ファイル名を入力してください。

(3)	出力
実行が完了すると、以下の項目が画面に出力されます。

![20](https://user-images.githubusercontent.com/40309394/54862758-b2a8b980-4d82-11e9-8ba1-0bad5a15b6b6.png)
 
`input files`　：入力したファイルが表示されます。

`training_genotype.csv`: 入力したトレーニングデータ（遺伝子型）ファイル

`phenotype_training.csv`: 入力したトレーニングデータ（表現型）ファイル

`target_genotype.csv`: 入力した予測用の遺伝子型ファイル

`Training data (phenotype, tab-delimited)`: トレーニングに使用した表現型ファイル

[Results] 

`rice_rootpheno_1_out.csv`: 出力された予測値 (CSV形式).
 
![image](https://user-images.githubusercontent.com/40309394/54862745-77a68600-4d82-11e9-90a3-5431d575dfbf.png)　rice_rootpheno_1_out.csvの内容(例)

**GSの各手法について**

`RR-BLUP`:
全てのマーカーに小さな効果(相加効果)があると仮定。多数の遺伝子が関わっている形質であると想定される場合に利用することをお薦めします。

`RKHS`:
優性効果やエピスタシスなどの予測に強い。多数の遺伝子が関わっており、相加効果以外が効いている形質であると想定される場合に利用することをお薦めします。


`LASSO`: 大量のマーカーの中でも少数のマーカーにのみ効果があると仮定。多数のマーカーがあるが少数の遺伝子が関わると想定される場合に利用することをお薦めします。


`LM`: 少数のマーカーにのみ効果があると仮定。すでに遺伝子が既知であり、その遺伝子が効果の大半の場合に利用することをお薦めします。


`LM with Interaction`:
少数のマーカーにのみ効果があると仮定。すでに遺伝子が既知であり、その遺伝子が効果の大半で相互作用があると想定される場合に利用することをお薦めします。





# バージョン情報
Version 1.0


# 問い合わせ先
小木曽映里　博士(理学)  

demeter@affrc.go.jp 

305-8518 茨城県つくば市観音台2-1-2 

農業・食品産業技術総合研究機構次世代作物開発研究センター



# 使用許諾
IonBreedersソフトウェアの利用は、非商用に限ります。
1. 研究目的での使用は無料で利用可能です。
2. IonBreedersの著作権は国立研究開発法人農業・食品産業技術総合研究機構(NARO)に帰属します。
3. 利用者は、本ソフトウェアを商用以外の目的で改変できるものとします。
4. 改変したソフトウェアは Web サイト等、公衆が視認できる媒体にて公開するものとします。
5. 改変したソフトウェアの改変部分に関しては、改変した利用者がその該当部分の著作権を保持します。該当箇所が分かるよう、ソースコードにその旨を記載することとします。
6. IonBreedersの販売、貸与、ライセンスの再利用、事業目的などへの利用はできません。商業利用のためには商業利用の許可が必要です。
7. NAROは、IonBreedersのダウンロードおよび使用によって直接的または間接的に引き起こされた、または引き起こされたと考えられるいかなる損害または損失についても責任を負いません。
8. IonBreedersは変更または事前通知なしに配布が取り消される可能性があります。IonBreedersを使用して得られた結果が学術誌等に使用されている場合は、IonBreedersの論文を引用してください。


（C）2019年 国立研究開発法人農業・食品産業技術総合研究機構(NARO)が著作権を有しています

# こちらを引用してください
Ogiso-Tanaka E, Yabe S and Tanaka T (2019)

**IonBreeders: semi-automated bioinformatics plugins toward genomics-assisted breeding.**

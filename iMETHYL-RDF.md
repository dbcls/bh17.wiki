## Member
* Tsuyoshi Hachiya
* Natsuko O. Shinozaki
* Yoko Okabeppu
* Shuichi Kawashima

## Introduction

* iMETHYL database http://imethyl.iwate-megabank.org/
* A multi-omics database, which includes the average, standard deviations, and CpG methylation distributions of monocytes and CD4+ T cells from over 100 Japanese individuals. This dataset is the first population epigenome dataset in the world.

![](http://imethyl.iwate-megabank.org/img/ex3.png)
![](http://imethyl.iwate-megabank.org/img/ex7.png)

## Aim of this BH

* Currently the iMethyl database can be accessed via JBrowse. 
* We will create the RDFized summary data and submit it to the NBDC RDF Portal.


## Data

|Chr	|Pos	|Median	|RI	|Mean	|SD	|cgID	|Promoter	|Exon	|Intron	|CGI	|CGI_shore	|Repeat	|TFBS	|TFBS_flanking	|DHS	|H3k27ac	|H3k4me1	|H3k4me3 |  
|:-----:|:----:|:----:|:-----:|:----:|:----:|:-----:|:----:|:----:|:-----:|:----:|:----:|:-----:|:----:|:----:|:-----:|:----:|:----:|:-----:|
|1	|10489|90.4545454545455	|27.7272727272727	|89.482047545773	|9.67699696540017|	NA|	1|	0|	0	|0	|0	|1|	0|	1|	1|	0|	0|	0|
|1	|10493|	86.6666666666667|	40.5714285714286|	84.9547202122622|	13.7942400174465	|NA|	1|	0|	0|	0|	0|	1|	0|	1|	1|	0	|0	|0|
|1	|10497|	94.7368421052632	|39.6111111111111	|88.6878929791116	|15.9469865860584|	NA	|1|	0|	0|	0|	0|	1|	0|	1|	1|	0|	0|	0|
|1	|10525|	100|	13.4696969696969	|96.0945871602964|	5.19703788404098|	cg14817997	|1|	0|	0|	0|	0|	1|	0|	1|	1|	0|	0|	0|
|1	|10542|	100|	16.3709677419355	|95.6888336006736|	6.3152356312852	|NA|	1	|0|	0|	0|	0|	1|	0|	1|	1|	0|	0|	0|
|1	|10563|	90	|34|	87.5632611244997|	11.5507795098037|	NA|	1	|0|	0|	0|	0|	1|	0|	1|	1|	0|	0|	0|
|1	|10571	|93.3333333333333|	21	|92.0896894585029|	7.68047774407343|	NA	|1	|0|	0|	0|	0|	1|	0|	1|	1|	0|	0|	0|
|1	|10577	|73.8636363636363|	41.25|	72.3504747375225|	13.4184631467411	|NA	|1	|0	|0	|0	|0	|1	|0	|1	|1	|0	|0	|0|
|1	|10579|	65.0452488687783|	47.8243284493284	|65.0463135562029	|14.3155116982422|	NA|	1|	0|	0|	0|	0|	1|	0	|1|	1	|0|	0|	0|

* For each CpG site in the human genome, we have several values  
  * "Chr": chromosome (hg19)  
  * "Pos": position (hg19)  
  * "Median": median methylation value (%) among >100 Japanese subjects  
  * "RI": reference interval value (%) among >100 Japanese subjects  
  * "Mean": mean methylation value (%) among >100 Japanese subjects  
  * "SD": standard deviation value (%) among >100 Japanese subjects  
  * "cgID": some CpG sites have cgID  
* We have 2 dataset tables
  * Monocyte http://purl.obolibrary.org/obo/CL_0000576 (23,941,843 CpGs)
  * CD4+ T cell http://purl.obolibrary.org/obo/CL_0000624 (24,037,541 CpGs)


## Results

* We discussed how to represent the summary data of CpG methylation and created the draft RDF model like below.
* The draft version of the RDF has been developed based on the RDF model.
* We plan to release the initial version vis NBD RDF portal by the end of this year.

### The scheme of the iMethyl RDF
![](https://user-images.githubusercontent.com/3634902/30468733-d80d5efc-9a27-11e7-8e81-2bc28650758f.png)

* Use purl.jp for the resource of iMethyl.
* Use FALDO to describe chromosomal position
* We 

## Learning about RDF
* Thanks to Okabeppu-san, we learned about RDF as described in the below link  
[[TrainingRDF]]
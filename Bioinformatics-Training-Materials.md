# Whole Genome Sequencing data analysis 

I am creating a tutorial for performing a whole-genome sequencing data analysis for beginners. First we will download any publicly available datasets from NCBI. We are mention the requirements of the data download such as Species, Technique of sequencing, tissue etc

[NCBI](https://www.ncbi.nlm.nih.gov/sra)

1. In order to downloading the dataset from NCBI database, we need to install the SRA toolkit. For macBook, we use the following command to install the [SRA toolkit](https://github.com/ncbi/sra-tools/wiki/02.-Installing-SRA-Toolkit) . 
``` bash
wget https://ftp-trace.ncbi.nlm.nih.gov/sra/sdk/current/sratoolkit.current-mac64.tar.gz .
```
If the SRA toolkit is working, it will produce some output by running following command.

``` bash
./fastq-dump --stdout -X 2 SRR32583844
```
2. Download the SRA whole-genome sequencing file using toolkit command 
```bash
./fastq-dump --split-files SRR32583844
```

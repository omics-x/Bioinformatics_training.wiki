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
This will download the paired-end reads as:

SRR32583844_1.fastq (forward reads)
SRR32583844_2.fastq (reverse reads)

3. Install the FastQC tools and BWA for reference alignment
```bash
brew install bwa
```
4. Get the human reference genome and decompress the genome file
```bash
wget https://ftp.ensembl.org/pub/release-113/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.primary_assembly.fa.gz .
gunzip Homo_sapiens.GRCh38.dna.primary_assembly.fa.gz
```
5. Index the human reference genome file 

```bash
bwa index Homo_sapiens.GRCh38.dna.primary_assembly.fa
```









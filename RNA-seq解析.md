# レファレンス配列のダウンロード
今回はマウスのため、[GRCm39](https://www.ncbi.nlm.nih.gov/assembly/GCF_000001635.27)を用いた

# 前処理
## パッケージのインストール

```
conda install -c bioconda trimmomatic
conda install -c bioconda fastqc
```
  
## アダプター配列のトリミングとQC
  
trimmomaticを用いてトリミングを行う。  
trimmomaticでは、アダプター配列を指定でき、いくつかの配列はプリセットで保存されている。  
アダプター配列ファイルへのシンボリックリンクを作成し、カレントディレクトリ上のファイルとして参照可能とする。  
`ln -s /Users/minami/opt/anaconda3/share/trimmomatic-0.39-2/adapters/TruSeq3-SE.fa`
  
trimmomatic. 
```
FILES=(dko-1PP-464-LEC1996_L1 dko-null-483-LEC1995_L1 wt-1PP-44-LEC1994_L0 wt-null-46-LEC1993_L0)
for file in ${FILES[@]}; do
trimmomatic PE -threads 10 -phred33 -trimlog trimlog_${file}.txt -summary summary_${file}.txt ${file}_1.fq.gz ${file}_2.fq.gz ${file}_trim_pair_1.fastq.gz ${file}_trim_unpair_1.fastq.gz ${file}_trim_pair_2.fastq.gz ${file}_trim_unpair_2.fastq.gz ILLUMINACLIP:TruSeq3-SE.fa:2:30:10 LEADING:20 TRAILING:20 SLIDINGWINDOW:4:15 MINLEN:30
done
```
  
fastqc. 
```
mkdir fastqc
for file in ${FILES[@]}; do
fastqc -t 10 --nogroup -o fastqc -f fastq {file}_trim_pair_1.fastq.gz ${file}_trim_pair_2.fastq.gz
done
```



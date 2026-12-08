# metagenome assembly

```bash
#!/bin/bash
#SBATCH -o asm.%j.out
#SBATCH -e asm.%j.err
#SBATCH -D .
#SBATCH -J ASM
#SBATCH -N 1
#SBATCH -t 2-00:00:00
#SBATCH -p large-gpu

module load SPAdes/3.15.5

spades.py \
    --meta \
    -t 16 \
    --pe1-1 Illumina_DNA_reads/combined_R1.trimmed.fastq.gz \
    --pe1-2 Illumina_DNA_reads/combined_R2.trimmed.fastq.gz \
    -k 21,33,55,77,111,121 \
    -o meta_spades
```    

# binning

```bash
#!/bin/sh
#SBATCH -o binning.%j.out
#SBATCH -e binning.%j.err
#SBATCH -p small-gpu
#SBATCH -N 1
#SBATCH -D .
#SBATCH -J BINNING
#SBATCH -t 1-0:00:00

module load samtools/1.15.1

### extract contigs
cd meta_spades
seqtk comp contigs.fasta | awk '{if($2 >= 1000) print $1}' > contigs_gt1kb.list
seqtk subseq contigs.fasta contigs_gt1kb.list > contigs_gt1kb.fasta

### run mapping and sorting bam files
mkdir binning
cd binning
for i in `cat samples.list`;do
    bbwrap.sh \
        ref=../contigs_gt1kb.fasta \
        in1=[path to trimmed reads]/${i}_R1_001.trimmed.fastq.gz \
        in2=[path_to_trimmed_reads]/${i}_R2_001.trimmed.fastq.gz \
        out=${i}.bam \
        t=16 \
        nodisk
    samtools sort -O bam -@ 16 ${i}.bam > ${i}.sorted.bam
    rm ${i}.bam
done

### summarize bam files
jgi_summarize_bam_contig_depths \
    --outputDepth depth_min1500.txt \
    --pairedContigs paired_min1500.txt \
    --minContigLength 1500 \
    --minContigDepth 2 *.sorted.bam

### run metabat
metabat2 -i ../contigs_gt1kb.fasta -a depth_min1500.txt -o bins/bin -t 24
```

# CheckM

```bash
#!/bin/bash
#SBATCH -o cm.%j.out
#SBATCH -e cm.%j.err
#SBATCH -D .
#SBATCH -p viz
#SBATCH --cpus-per-task=32
#SBATCH --mem=500G
#SBATCH --time=1-0:00:00
#SBATCH -J checkm

checkm lineage_wf -f CheckM.txt -t 36 -x fa MAGs checkm_out --pplacer_threads 1 --tab_table
```

# GTDB-Tk

```bash
#!/bin/bash
#SBATCH -o gt.%j.out
#SBATCH -e gt.%j.err
#SBATCH -D .
#SBATCH -p viz
#SBATCH --cpus-per-task=32
#SBATCH --mem=500G
#SBATCH --time=1-0:00:00
#SBATCH -J gtdbtk

gtdbtk classify_wf  --genome_dir MAGs --out_dir gtdbtk_out --cpus 32 --pplacer_cpus 1 -x fa
```

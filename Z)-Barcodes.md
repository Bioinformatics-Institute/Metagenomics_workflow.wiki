```
BacF-bac	CCTACGGGNGGCWGCAG
Uni18SF-euk	AGGGCAAKYCTGGTGCCAGC
F1-for	GAAGGGCACCACAAGAACGC
806R-bac	GACTACHVGGGTATCTAATCC
Uni18SR-euk	GRCGGTATCTRATCGYCTT
153R-for	CCACCTATCACAYAATCATG
```

To run fastq-multx on multiple reads at the same time, run:

```
# split pooled samples by using their barcode sequence
splitFiles="fqMultx"
mkdir -p $splitFiles

# run fastq-multx reading the primer sequences from the file barcodes.txt
# allow 2 missmatches

# to run on multiple files in the directory
# extract only the R1 of the pair
for fqfileR1 in *R1_001.fastq
do
    # replace "_R1_" with "_R2_" to get R2 file name
    fqfileR2=`echo $fqfileR1 | sed s/_R1_/_R2_/`
    
    echo "processing $fqfileR1"
    fastq-multx -B barcodes.txt $fqfileR1 -m 2 -o $splitFiles/%_$fqfileR1 -x

    echo "processing $fqfileR2"
    fastq-multx -B barcodes.txt $fqfileR2 -m 2 -o $splitFiles/%_$fqfileR2 -x

done 
```
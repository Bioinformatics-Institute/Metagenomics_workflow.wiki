# Performing QC on the merged data

This next step takes the merged fastq files from the previous step and performs quality checking on the reads.   

Quality checking is always recommended and there are 2 different ways to do it.  
  
1) Perform the quality checking before merging (last step) using a tool like trimmomatic or SolexaQA++ dynamictrim + lengthsort.   
* The advantage of this is that you know you are starting from square one with high quality reads. You can also get graphical outputs of quality from these programs which you won't get from vsearch. The disadvantage of this is time investment.

2) Merge the raw reads and then quality check only with vsearch's inbuilt quality checking tools. 
* The advantage of this is that it works faster than doing it in two separate steps. The disadvantage is that it is not as strict as quality checking before analysis and you get less reporting information about what is happening. 

The decision on which way to do it is always up to you. What would I usually do? - I prefer the second way for the shorter time frame and reduced coding.  

Below is code to perform quality checking with vsearch using the -fastq_filter function

```
for i in $WORKDIR/mergedFastq/*.fq    
do    
IN=$i;    
OUT=${IN%.fq}.fasta    
vsearch -fastq_filter $IN -fastq_maxee 1.0 -fastaout $OUT --notrunclabels --log $WORKDIR/logsfastq_filter.log;		   		
done    
```

Let's go through it in small chunks

```
for i in $WORKDIR/mergedFastq/*.fq    
```


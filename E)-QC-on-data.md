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

The output of our last step went into this ".../mergedfastq" folder. In that folder we have a set of merged fastq files which we renamed to end in ".fq". This loop will go through all of them.

```
IN=$i;    
OUT=${IN%.fq}.fasta
```

Much like in the previous example we want to use variables to make our code readable while also developing output names. Each file in the folder will get read once as "$i" but we will reassign it to "$IN". Strictly this isn't needed but it makes things easier to read and understand. Notice there is only one file as input here - again because of the merging.

The second line takes the "$IN" file and uses it to create a new variable "$OUT". This "$OUT" variable is going to represent the output file name from this command. We once again are using string substitution to change the file name. During quality checking the file goes from fastq to fasta because once a read passes the quality checking the line containing the quality information is deleted. Therefore, we are taking the original file name and replacing .fq with .fasta to make this change clear. 

E.g. $IN = "sample1.fq" -> $OUT = sample1.fasta

```
vsearch -fastq_filter $IN -fastq_maxee 1.0 -fastaout $OUT --notrunclabels --log $WORKDIR/logsfastq_filter.log;
```

This command is performing the quality checking itself. We call the function "fastq_filter" using vsearch, we pass it a file and set our other options. 

"-fastq_maxee 1.0" - This is setting the number of expected errors allowed in a seqeunce. Any sequence with more than this many expected errors will be discarded. The expected number of errors represents the average of all the phred scores in a seqeunce. This takes the whole sequence into account rather than looking at each base individually. For example a score of Q=20 for a base at one position indicates a 99% chance of that base (in that position) being correct. If all the bases in a sequence had a Q=20 then the expected error for that sequence would therefore be 1. If the average Q score was higher the expected error goes down.

"--notrunclabels" - This will keep the entire sequence header in the file. Without this the header line will be cut at the first tab or space. 

"--log" - Self explanatory. The directory and file where the log will go for this part of the process.

Other options to consider 

"--fastaout_discarded" - Keep the discarded reads here

"--fastq_maxns" - The maximum number of n's in a sequence 

"--fastq_minlen" - Minimum length to keep (vice versa for maxlen)

"-fastq_truncqual" - Quality check on a base by base level. Starts at first base and works through discarding any seqeunce where a base falls below this level

After this we can also see the size of the files has reduced, largely due to removing 2 lines from each sequence when the going from fastq -> fasta 

Where are we now?    
We have cleaned merged files in fasta format!

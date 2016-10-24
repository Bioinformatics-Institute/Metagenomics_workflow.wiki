# Performing some minor non-analysis

These sections of code don't do any 'analysis', but we use it to prevent errors with later steps (which caused a lot of headaches). And also to perform general formatting.

```
for i in $WORKDIR/mergedFastq/*.fasta   
do   
NAME=`basename ${i%.fasta}`   
sed "-es/^>\(.*\)/>\1;barcode=AAAAAAAAAAAA;barcodelabel=$NAME;/" < $i > $WORKDIR/cleanedReads/$NAME.fasta   
done    
```

This just adds in a barcode to the top of each file which prevents later problems. If you use head on the file before and after you will see it has been added on the header line.

```
cat $WORKDIR/cleanedReads/*.fasta > $WORKDIR/seqs_filt.fa
```

This takes all the individual fasta files and puts them into one extra large fasta file. This file is the one we will use for clustering and then OTU assignment etc. All the later methods require having one file only therefore we move from our set of filtered and merged files into one large fasta file. 

Now we will start using our helper scripts. These are a collection of scripts that can be used to perform some minor functions. This particular script will count the number of sequences we currently have after all of our pre-processing steps. 

```
python2.7 $HELPERDIR/count_seqs_per_sample_uparse.py -i $WORKDIR/seqs_filt.fa -o $WORKDIR/seqs_filt.count
```

Breaking it down part by part -    
"python2.7" - This is telling our machine to use a specific version of python. This is needed because the script was designed for this version of python and updates may break it. This is something you often see with free open source software where developers aren't constantly monitoring updates.     

".../count_seqs_per_sample_uparse.py" - This is the name of a python script, denoted by the '.py'. And the name gives it's function pretty clearly. This script is part of a set of scripts kept in a github repository that help format and understand usearch/vsearch data. The repository is here: https://github.com/leffj/helper-code-for-uparse.    

"-i $WORKDIR/seqs_filt.fa -o $WORKDIR/seqs_filt.count" - Our input is the file which we built in the last step of combined sequences. And we output a file which will just contain the number of sequences. It is labeled as a ".count" but in reality it is just a plain text file. 

Where are we now?   
We have one large fasta file full of cleaned, merged sequences.
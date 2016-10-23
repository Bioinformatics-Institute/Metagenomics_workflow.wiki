# Performing some minor formatting

This code doesn't do any 'analysis' but we use it to prevent an error with later steps which caused a lot of headaches.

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

Where are we now?   
We have one large fasta file full of cleaned, merged sequences.
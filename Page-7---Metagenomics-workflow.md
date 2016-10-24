# De-replicating our set of sequences

De-replicating the set of sequences is crucial to allow any analysis to actually proceed. Clustering and assigning taxonomy is a hugely computational intensive task even when only working with a small set of sequences. Trying to perform these steps on our full set of sequences is a bad idea. De-replication also prevents lots of repetition in the data set. This won't affect later analysis because we are only trying to identify what is in our samples right now, not quantify the abundances. 

Below is the full code we would use to perform de-replication.

```
vsearch -derep_fulllength $WORKDIR/seqs_filt.fa -output $WORKDIR/seqs_filt_derep.fa -sizeout --minuniquesize 2 --notrunclabels --log $WORKDIR/logs/derep_fulllength.log
```

Let's break it down part by part

"vsearch -derep_fulllength" - This is similar to all the previous functions. We are using vsearch and calling the derep_fulllength function. When de-replicating a seqeunce is considered the same only if it is the same length and has the same nucleotide sequence (very strict).

"$WORKDIR/seqs_filt.fa -output $WORKDIR/seqs_filt_derep.fa" - These are the inputs and outputs. Maintaining good naming conventions so anyone else working with them will easily be able to understand what's going on

"-sizeout" - Add abundance annotations to the output fasta file (add the pattern ";size=integer;" to sequence headers). 

"--minuniquesize 2" - Anything with only one copy in the data set will be discarded. These are in such small abundance that we consider them to be sequencing errors. 

"--notrunclabels --log $WORKDIR/logs/derep_fulllength.log" - Don't cut off any part of the header and also keep a log of what has happened. 

We can reuse the counting sequences script to see how many replicates were removed.   

Where are we now?   
We have one set of sequences which has been de-replicated.   
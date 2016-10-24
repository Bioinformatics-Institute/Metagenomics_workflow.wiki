# Mapping reads to clusters

This step is working towards having an OTU table with abundances by re-mapping our reads to the list of OTU's.    
It is taking seqs_filt.fa, which is our cleaned + merged reads, and using a global alignment algorithm to map the reads to the new OTU's. This way we can estimate abundances of reads per OTU.

```
vsearch -usearch_global $WORKDIR/seqs_filt.fa -db $WORKDIR/rep_set_numbered.fa -id 0.97 -strand plus -uc $WORKDIR/readmap.uc --notrunclabels --log $WORKDIR/logs/map_reads_to_clusters.log
```

Breaking it down

"vsearch -usearch_global $WORKDIR/seqs_filt.fa" - Our input and call to function. 

"-db $WORKDIR/rep_set_numbered.fa" - The "database" we are searching against. In this instance we use our own set of OTU's as the database. 

"-id 0.97 -strand plus" - The similarity required to count as a hit and telling to only search the plus strand as opposed to searching both strands. This means we search only the sequence we see in the seqs_filt.fa rather than searching for that sequence as well as it's reverse complement.

"-uc $WORKDIR/readmap.uc "

"--notrunclabels --log $WORKDIR/logs/map_reads_to_clusters.log" - UC refers to the output file. UC stands for UCLUST and is a format for storing alignment hits. Detailed explanation is here http://www.drive5.com/uclust/uclust_userguide_1_1_579.html#_Toc257997686

Logs and notrunclabels as usual.

What do we have now?   
We have our representative OTU set and we also have information about what reads are mapping to those OTU's and in what abundances. 
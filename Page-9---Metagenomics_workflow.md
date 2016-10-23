# Clustering of sequences

Now we are going to build OTU's by clustering similar sequences together. We will take our set of de-replicated, sorted and cleaned sequences and use those to cluster. 

The clustering algorithm we use starts from the first sequence in the data set and then looks through the rest of the set for others which can be assigned to this cluster at the specified clustering similarity threshold. This is obviously affected by the ordering of the sequences and is something to consider/remember. The code is below.
_* This step can take ~30mins -> hour on our data set, do we want to "cheat"?_

```
vsearch -cluster_fast $WORKDIR/seqs_filt_derep2.fa --id 0.97 -relabel OTU_ --consout $WORKDIR/rep_set.fa --notrunclabels --log $WORKDIR/logs/cluster.log
```

Breaking it down,
"vsearch -cluster_fast $WORKDIR/seqs_filt_derep2.fa" - The call to a vsearch function and our input file.

"--id 0.97" - This is the level of identity required to be considered an OTU or to be placed in the same cluster. 0.97 is standard but you can move it up or down as required. 

"-relabel OTU_" - Take each sequence and relabel it using the phrase "OTU_" + the number. E.g. in the file we may have seq1, seq2, seq3 etc and they will all change to OTU_1, OTU_2 etc. This is done for consistency and understanding with what people expect later. 

"--consout $WORKDIR/rep_set.fa" - Output cluster consensus sequences to this file. For each cluster, a multiple alignment
is computed, and a consensus sequence is constructed by taking the majority symbol (nucleotide or gap) from each column of the alignment. Columns containing a majority of gaps are skipped, except for terminal gaps.

Log and notrunclabels are the same as usual.

Other options to consider?

Do you want to change your clustering ID? Can change depending on how strict or loose you want your clustering to be and also can be affected by the expected sequence similarity for your data. 

"--centroids" - Pass in starting points for each of your clusters. This could be useful if you have a set of representative sequences you wish to cluster around. 

"--minseqlength" - This defaults to 32, so all clusters will only be made if the OTU consensus seqeunce is at least 32 nucleotides. Can be customized if you're expecting shorter sequences. 

"--maxseqlength" - Opposite of above. Defaults to 50,000 but may be changed to remove long repetitive sequences for example.

"--threads" - As this is a mostly memory intensive process this won't increase performance much but can be considered

"--cluster_smallmem" - If you're worried about memory requirements 
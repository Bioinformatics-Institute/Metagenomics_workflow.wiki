# Chimera checking

Now we have OTU's which have been built from small sequences and we want to be sure that each OTU represents an actual seqeunce from one "species" not just a random shuffling of sequences which have been broken up. The code is presented below

```
vsearch --uchime_ref $WORKDIR/rep_set.fa --chimeras $WORKDIR/chimeras.fa --nonchimeras $WORKDIR/no_chimera_rep_set.fa --sizeout --db /home/Cawthron/Desktop/Workshop_files/databases/pr2/gb203_pr2_nogap.fasta --notrunclabels --log $WORKDIR/logs/chimeras.log
```

"vsearch --uchime_ref $WORKDIR/rep_set.fa" - Call to the function and input file

"--chimeras $WORKDIR/chimeras.fa" - Our set of set of chimeric sequences, this will be an output of every OTU identified as a chimera.

"--nonchimeras $WORKDIR/no_chimera_rep_set.fa" - Put the OTU's which are NOT chimeras in this file

"--sizeout" - Keep the size of the cluster in the heading of the sequence. Similar to earlier, may be used in later functions so worth keeping this information.

"--db /home/Cawthron/Desktop/Workshop_files/databases/pr2/gb203_pr2_nogap.fasta" - This is our fasta database of expected sequences. It is used as the check for chimeras. Any sequences which hit multiple parts of this database will be considered to be a chimera. 

Log and no trunc labels are the same as usual

Other options to consider?   

You can change your chimera database, the database we're using is the same as the one used to assign taxonomy later. 

"--threads" - This process can be multithreaded, as it is made up of many different individual questions so use this option to maximize efficiency. 

Some minor formatting with a helper script. 

```
python2.7 $USEARCHDIR/fasta_number.py $WORKDIR/no_chimera_rep_set.fa "OTU_" > $WORKDIR/rep_set_numbered.fa
```

This uses another Python helper script to assign each sequence a label corresponding to "OTU_X" making identification easier later and helping to provide meaning to the sequences. 

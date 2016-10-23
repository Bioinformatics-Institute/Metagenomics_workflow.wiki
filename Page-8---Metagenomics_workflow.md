# Sorting the sequences by "size"

This function has a misleading name. The sequences are not being ordered by their length or number of nucleotides, but by their abundance.    
* "Size" = abundance.     
This information is currently stored in the header of each sequence, as we added it with the sizeout option in the last step. The code is below   

```
vsearch -sortbysize $WORKDIR/seqs_filt_derep.fa -output $WORKDIR/seqs_filt_derep2.fa -minsize 10 --notrunclabels --log $WORKDIR/logs/sortbysize.log
```

Breaking it down by parts,

"vsearch -sortbysize" - The function call, same ideas as previously.   

"$WORKDIR/seqs_filt_derep.fa -output $WORKDIR/seqs_filt_derep2.fa" - Our input and output files.   

"-minsize 10" - This is an option defining what we would consider a "low" abundance sequence. Anything that has less than copies is going to be defined as low abundance and then removed from the data set. This option can have a big influence depending on what you're aiming to find. 

"--notrunclabels --log $WORKDIR/logs/sortbysize.log" - Don't trim the header labels, and keep a log.

Options to consider here?

* What should you set your minimum size to be? It's a trade off between removing too many sequences vs keeping things which may be errors. 

"--maxsize" - This option is the opposite of the minsize option, it will remove overly dominant sequences. This is useful to use if one species is likely to be overly dominant in the data set, but you are are also uninterested in that species.

"--sortbylength" - Does it make more sense to sort everything by the sequence length? Which option you choose will have an effect on downstream analysis. Clustering methods should be considered when deciding which option to take here.  
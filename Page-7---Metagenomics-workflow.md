

```
vsearch -derep_fulllength $WORKDIR/seqs_filt.fa -output $WORKDIR/seqs_filt_derep.fa -sizeout $min_size --notrunclabels --log $WORKDIR/logs/derep_fulllength.log
```
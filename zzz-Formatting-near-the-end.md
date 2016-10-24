# Some minor formatting and conversion of file types

This will use a helper script and take our mapped reads in UCLUST format and move them into an OTU text table that can be opened in Excel.

```
python2.7 $USEARCHDIR/uc2otutab.py $WORKDIR/readmap.uc > $WORKDIR/otu_table.txt
```

This will take our text OTU table and convert it into a .biom table. A .biom file. BIOM stands for biological observation matrix and is a way to work with data in QIIME. More information here - http://biom-format.org/

```
biom convert -i $WORKDIR/otu_table.txt -o $WORKDIR/otu_table.biom --table-type 'OTU table' --to-hdf5
```

Where are we now?   
We have a biom table for input to QIIMe and a OTU_table which is easily readable by humans. 
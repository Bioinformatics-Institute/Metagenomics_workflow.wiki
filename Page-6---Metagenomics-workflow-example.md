# Performing some minor formatting to allow everything to work with QIIME later on

This code doesn't do any 'analysis' but we use it to prevent an error which caused a lot of headaches.

```
for i in $WORKDIR/mergedFastq/*.fasta   
do   
NAME=`basename ${i%.fasta}`   
sed "-es/^>\(.*\)/>\1;barcode=AAAAAAAAAAAA;barcodelabel=$NAME;/" < $i > $WORKDIR/cleanedReads/$NAME.fasta   
done    
```

This just adds in a barcode to the top of each file which prevents later problems. If you use head on the file before and after you will see it has been added on the header line.

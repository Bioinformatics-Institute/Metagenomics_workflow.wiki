# Assigning taxonomy to our OTU's

Now we have OTU's and we have abundances of them we want to work on finding their function. This is usually done by assigning taxonomy to them based on matches with a reference database. We assume that if two sequences are similar enough then they have a similar function.  

```
assign_taxonomy.py -i $WORKDIR/rep_set_numbered.fa -o $WORKDIR/rdp_assigned_taxonomy -m uclust -c 0.97 -t $Taxonomy_reference -r $Taxonomy_database
```

Breaking it down - This is QIIME so a help page is available http://qiime.org/scripts/assign_taxonomy.html

"assign_taxonomy.py -i $WORKDIR/rep_set_numbered.fa -o $WORKDIR/rdp_assigned_taxonomy" - Making a call to the assign taxonomy function which is in QIIME. We pass it our representative set as input and we give a folder for the output. This is because we will produce a set of output files so we need a folder rather than a single file.

"-m uclust" - This is the method used to assign the taxonomy. Detailed information here http://drive5.com/usearch/manual/uclust_algo.html

"-c 0.97" - The confidence to label and OTU with an assignment. Basically represents the sequence similarity needed to assign a taxonomy.

"-t $Taxonomy_reference -r $Taxonomy_database" - The databases we are searching against for our taxonomic assignments. We set these earlier. One contains the fasta sequences we search against for alignments and the other contains the taxonomic information which is applied if the corresponding sequence alignment is found. 
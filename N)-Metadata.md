# Adding in metadata 

This adds the OTU id and the assigned taxonomy to the OTU table

```
biom add-metadata -i $WORKDIR/otu_table.biom --observation-metadata-fp $WORKDIR/rdp_assigned_taxonomy/rep_set_numbered_tax_assignments.txt --sc-separated taxonomy --observation-header OTUID,taxonomy -o $WORKDIR/otu_table_wTax.biom
```

Breaking it down

"biom add-metadata -i $WORKDIR/otu_table.biom" - biom is a data striucture and has scripts which can edit it. Their functions are inbuilt as part of QIIME. One function is add-metadata. -i is our input file, our OTU_table in biom format. The table does not currently have any taxonomy assigned and that is the metadata we are adding to it.

"--observation-metadata-fp $WORKDIR/rdp_assigned_taxonomy/rep_set_numbered_tax_assignments.txt" - This is the place where we will find all the data about the taxonomic assignments. It is the folder we generated a couple of steps previously. 

"--sc-separated taxonomy --observation-header OTUID,taxonomy" - This provides information to the function about how the taxonomy assignments are formatted. 

"-o $WORKDIR/otu_table_wTax.biom" - The output folder

This converts from .biom format to a tab seperated table format

```
biom convert -i $WORKDIR/otu_table_wTax.biom -o $WORKDIR/otu_table_wTax.txt --table-type 'otu table' --header-key taxonomy --to-tsv
```

Where are we now?
We have an OTU table with and without taxonomy!
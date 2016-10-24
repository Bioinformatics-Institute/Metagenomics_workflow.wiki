# Generating some summary files

Summarise taxonomy results by using QIIME's built in scrips to summarise by raw counts and also by proportions.

By Proportions   
```
summarize_taxa.py -i $WORKDIR/otu_table_wTax.biom -o $WORKDIR/tax_summary_proportion --suppress_biom_table_output
```

Raw counts    
```
summarize_taxa.py -a -i $WORKDIR/otu_table_wTax.biom -o $WORKDIR/tax_summary_count --suppress_biom_table_output
```
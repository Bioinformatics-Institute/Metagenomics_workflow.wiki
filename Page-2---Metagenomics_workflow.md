# **2 - Set up of some basic variables for the workflow**

The first thing we will do is enter into QIIME's virtual environment
While we won't be performing much analysis with QIIME this allows us to use scripts from QIIME later in the analysis

`source /home/qiime/qiime-current/activate.sh`

Now your screen should have "(venv)" on the left hand side of the command line.

This indicates that QIIME is running and any of the scripts within it are ready to go when we need them


Let's set some variables. This will make our code look sexier in later steps, help prevent errors, and also save our fingers from typing repetitively as 
Bioinformaticians are lazy, and like to use variables as much as possible when performing an extended workflow or analysis.

The code below would be how I set them up. When you do it, the paths will need to be customized to suit your paths.

`# Directories`  
`HELPERDIR='/home/Cawthron/Desktop/Workshop_files/helper-code-for-uparse-master'`   
`USEARCHDIR='/home/Cawthron/Desktop/Workshop_files/python_scripts'`   
`Output=vsearch_metagenomics_$(date | sed -e 's/ /_/g')`   
`dataDIR='/home/Cawthron/Desktop/Workshop_files/SCE'`   
`WORKDIR='/home/Cawthron/Desktop/Workshop_files/SCE/Output'`   
`Chimera_database='/home/Cawthron/Desktop/Workshop_files/databases/pr2/gb203_pr2_nogap.fasta'`   
`Taxonomy_database='/home/Cawthron/Desktop/Workshop_files/databases/pr2/gb203_pr2_nogap.fasta'`    
`Taxonomy_reference='/home/Cawthron/Desktop/Workshop_files/databases/pr2/gb203_taxo_qiime.txt'`   





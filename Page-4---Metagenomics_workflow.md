Moving onto some analysis work   

The first step is to merge pairs of reads together - Merging reads involves taking read 1 and read 2 for each pair and combining them into one fastq.   
This process involves going through the end of each file and looking for places where the DNA is overlapping. 

Things to consider when performing merging include 
* Merged length of sequences   
* The number of errors you will allow - These are errors in the part of the sequence where the overlap happens   
* If the output should be in fastq or fasta format - Depends on what sort of filtering you've done beforehand   
* Quality of bases before discarding the sequences   

Here is a section of code you can use to perform merging on a set of sequences.   
Remember $DATADIR and $WORKDIR are variables representing paths which we set up earlier.    

```
for i in $DATADIR/*_R1_001.fastq  
do   
R1=$i;   
R2=${R1%_R1_001.fastq}_R2_001.fastq;   
SAMPLE=`basename ${R1%_L001_R1_001.fastq}`;   
vsearch -fastq_mergepairs $R1 -reverse $R2 -fastqout $WORKDIR/mergedFastq/$SAMPLE.fq -fastq_truncqual 3 -fastq_minmergelen 200 -eetabbedout $WORKDIR/$SAMPLE"_errors.txt"      
done   
mv $WORKDIR/*errors.txt $WORKDIR/errors    
```

Lets break it down into digestible chunks

```
for i in $DATADIR/*_R1_001.fastq  
```
First the loop. This means go through every file in the directory which has the ending "_R1_001.fastq" which is all the read one files. The reason we only go through the read one files is because we use the R1 file name to identify the corresponding R2. And we use string substitution to get the R2 file for the call to the function...


```
R2=${R1%_R1_001.fastq}_R2_001.fastq;   
SAMPLE=`basename ${R1%_L001_R1_001.fastq}`; 
```
This is the part where we establish names for output files and we also identify R2 of the fastq file.   
The first line takes the $R1 variable we generated using the for loop and uses string substitution to find the corresponding R2. We take the $R1, which has the name of a file, and we replace the end of the file name with a small change "_R1_" -> "_R2_" which will give the file name for the corresponding pair

The second part uses a bash function called basename in conjunction with string manipulation to generate a variable called $SAMPLE that will be used as the output file name. basename will remove the path from the file name   
/path/to/file/1.fq -> 1.fq   
And the string manipulation works the same as it did for finding R2. Take the end of the string and remove a section, but this time rather than replace it with a corresponding pair name we just remove it and leave it blank.   
So if we started with a file called "/path/to/file/S1_L001_R1.fastq" we now have saved "S1" in the variable $SAMPLE

```
vsearch -fastq_mergepairs $R1 -reverse $R2 -fastqout $WORKDIR/mergedFastq/$SAMPLE.fq -fastq_truncqual 3 -fastq_minmergelen 200 -eetabbedout $WORKDIR/$SAMPLE"_errors.txt"   
```
This part of the code is the merging section. We call the function "vsearch fastq_mergepairs" which is a function to merge paired reads, as the name suggests.   
We pass some parameters to the function, $R1 and $R2 represent our reads. These variables come from the loop and from the string manipulation above. You can also just give the files as absolute or relative paths, e.g. "...mergepairs ./file1.fq ./file2.fq ..."   
"-fastqout" tells vsearch to output the results in fastq format. This means the quality information is kept. Because we haven't done any cleaning yet we want to preserve this information, but if your reads had all been pre-processed then you could output in fasta format, which is simpler.   

"-fastq_truncqual" will remove any reads which have a phred score of 3 or below. This is a very low number and no reads should be coming off the machine at quality this low, but it's a good option to include.  
 
"-fastq_minmergelen" is setting the minimum read length AFTER merging to allow a read to be kept. Anything merging with a total length below this will be removed from the data set. 

"-eetabbedout" is the error and statistics file generated and we are directing it with this option. Most of the time this file isn't important but if something goes wrong it will help you identify the cause of any problems you're seeing.    

Other options we could have used include - 
"--fastqout_notmerged_fwd/rev" - Will put the reads which aren't merging into these files.   
"--threads" - If working on a compute cluster you can give vsearch more cpu's to work with to speed up the process.   
"--fastq_maxdiff" - How many errors do you expect in the overlap region. Can have a big influence on the overall merging success. The default is 5.
"--fastq_maxlen" - Discard sequences longer than this length. 
"--fastq_maxmergelen" - Set a maximum rather than a minimum merging length

Always more options available in the manual.

Where are we now?    
We have taken our R1 and R2 files and combined them into one fastq file for further processing.
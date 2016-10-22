2 - Set up of some basic variables for the workflow

The first thing we will do is enter into QIIME's virtual environment
While we won't be performing much analysis with QIIME this allows us to use scripts from QIIME later in the analysis

#source /home/qiime/qiime-current/activate.sh

Now your screen should have "(venv)" on the left hand side of the command line
This indicates that QIIME is running and ready to go if we need it

Let's set some variables. This will make our code look sexier in later steps and save our fingers from typing
Bioinformaticians are lazy and like to use variables as much as possible

Refer to TopHat manual and tutorial for a more detailed explanation:

    https://ccb.jhu.edu/software/tophat/manual.shtml
    https://ccb.jhu.edu/software/tophat/tutorial.shtml

TopHat2 basic usage:

#tophat2 [options] <bowtie_index> <lane1_reads1[,lane2_reads1,...]> <lane1_reads2[,lane2_reads2,...]>

Extra options specified below:

    '-p 2' tells TopHat to use 2 CPUs for bowtie alignments
# The current pipeline can only produce the variant calling format for the aligned reads. 
- The reference genome used for mapping is ARS-UCD1.2 which is available in the "/proj/breedmap/REF" folder, and the indices for the reference genome are 
  available in the "/proj/breedmap/scripts/indexes".
- In the "/proj/breedmap/scripts" section we have various NF-scripts, our focus is mainly on 'main.nf' and 'fastp.nf'.
- We will be using the 'fastp.nf' for trimming the reads with the default set of parameters before running the data samples through the 'main.nf' pipeline.
- In 'main.nf' specify the paths for trimmed reads and the reference genome indices.
- "/.nextflow run main.nf" use this command to run the pipeline after specifying the input constraints.
- In the case of the variant calling we are using the tool named Delly, "module load delly" use this command to create a Delly environment and then run the 
  'main.nf' script.
- If the pipeline is stopped because of any error/warning, after fixing the error run this command to resume the pipeline "/.nextflow run main.nf - 
  resume".
  instead of running the whole process again.
- The output files are located in the folders specified in the pipeline.
- This is just to understand the execution workflow, do not run this on the terminal.
# To run the pipeline on a server.
- Run the pipeline using the QSUB job scheduler. Depending on the requirement, adjust the parameters inside "run_nf_breedmap.sh"(Memory and cpu 
  allocation are specified). 
- And use this command "qsub run_nf_breedmap.sh " to execute the job.
- Go to the current working directory and check the log files for the status of the job.
- or qstat for checking the status.

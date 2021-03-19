# Meeting 2021-03-19
Tomas
Will send Breedmaps proposal and Formas feedback, next week talk about how to revise the application
Will ask Marcus for Password. 

Phanindra
Working on SVs 
Will upload Nextflow
Will get genome alignments for Ajith
Will ask Fernando about files and what has been done to them.
Then two more folders 9 in this, 
Reminder: If it is Bos Taurus it is probably SRB and RDC is just English for SRB.

Jenny
The huge inversion is kind of sus
Summary statistics are questionable, will do a short literature study on distribution of SVs to expect.
Will check best practice for when to join datasets.

# Meeting 2021-03-05
Tomas

Phanindra

Bala

Jenny
-- Breakpoint notation is a problem (https://bioconductor.org/packages/devel/bioc/vignettes/StructuralVariantAnnotation/inst/doc/vignettes.html

Lars
-- Feedback Explain where the reference feedback comes from. Do a simulation study to verify that the pipeline works, keep a perspective on size of genome. 

Tomas
--Feedback, put a data science perspective. How is our data distributed compared to other research and "gold standard" ONT. Also explain Workflow managements importance and our messy use of software. 

https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6057526/
https://rdrr.io/bioc/RSVSim/man/simulateSV.html



# Meeting 2021-02-26
Tomas
-- Still needs to do a small course to introduce the subject. My sincere apologies
-- Meeting on 2021-03-05 needs to be schedule at 12:00.
-- Got questions about Delly

Phanindra
-- Spoke to Renee, he will sort it out

Jenny


# Meeting 2021-02-19
Tomas
--Still needs to do a small course to introduce the subject.
--Meeting on 2021-03-05 needs to be schedule at 12:00.

Phanindra
--Reading a lot of papers.

Jenny
-- Working on summarizing all vcf files. Looking at SURVIVOR in python. Will work on verifying SURVIVOR result

# Meeting 2021-02-05

Tomas
--Talk to Maulik
--Compile some interesting software

Jenny
--Got Gallo working, will prepare a small presentation for next week. 

Bala and Phanindra
-- Got 4 VCF files and 20 mapped BAMfiles, currently delayed by Delly not running.

# Extra meeting 2021-01-25

To do list before the meeting:

Tomas
- Ensure Jenny got an account.

Jenny
- Read the material on Breedmaps, graph genome sand Nextflow.

Phanindra and Bala
- Continue working to verify software works and put Nextflow scripts on Github.
- Location of files: /proj/breedmap/NOBACKUP/results
- Aligned reads, VCF files, markedup-files are seperately stored in their respective folders.


# Friday Meeting 2020-01-15
Objectives for 2020-01-29:
Write introduction describing the structural variations we may encounter.
Write materials and methods on how Delly and (if necessary) other software find them.

# Friday Meeting 2020-12-04 (held Monday 2020-11-23)
Three things to do for next week:

## Todo list
* Schedule meeting with Ajith (Tomas)
* Finishing the writing assignment (both)
* See if you can get a Nextflow pipeline working, and put the code on Github (both)

# Friday Meeting 2020-11-20 (held Monday 2020-11-23)

## Learning-writing assignment
Prepare introduction of MSc project section explaining structural variations explaining:
* Definition of Structural Variations
* Types of Structural Variations
* Tools to detect the different signatures for structural variations (we start with Delly but based on the literature review you did before we probably will add more to have at least one software using each different kind of signature available from short read data).

This article is a good starting point.
https://www.frontiersin.org/articles/10.3389/fbioe.2015.00092/full

## Todo list
* Ask Renaud to hold tutorial for Nextflow on Planetsmasher --> He is busy for the next three weeks, I will check with Julie if we have something Planetsmasher specific and Renaud also recommends the Nextflow documentation which includes basic concepts and first script.
* Use Github wiki for learning notes.
* Evaluate, do we need to mark duplicates with Picard?


## Other points
* Bedtools provide the tool to turn BAM to BEd: https://bedtools.readthedocs.io/en/latest/content/tools/bamtobed.html
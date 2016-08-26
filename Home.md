# Welcome to the RiveraLab wiki!   

Mouse Reference Genome Using for filtering:  
http://www.ncbi.nlm.nih.gov/genome/52?genome_assembly_id=279711# 

**Metaphlan2 Command-line Arguements:**  

**Control Data Example Command$** python metaphlan2.py ./Non_QC_Mouse_Data/Control_Data/C2_CTTGTA_L002_R2_001.fastq --bowtie2out ./profiled_samples/Non_QC_profiled_samples/C2_R2_metagenome_bowtie2_out.txt --nproc 40 --input_type fastq --mpa_pkl ~/Rivera_2016/biobakery/metaphlan2/db_v20/mpa_v20_m200.pkl --bowtie2db ~/Rivera_2016/biobakery/metaphlan2/db_v20/mpa_v20_m200 > ./profiled_samples/Non_QC_profiled_samples/profiled_C2_R2_metagenome.txt  

**Exp Data Example Comannd$** python metaphlan2.py ./Non_QC_Mouse_Data/Exp_Data/M1_ACAGTG_L002_R1_001.fastq --bowtie2out ./profiled_samples/Non_QC_profiled_samples/M1_R1_metagenome_bowtie2_out.txt --nproc 40 --input_type fastq --mpa_pkl ~/Rivera_2016/biobakery/metaphlan2/db_v20/mpa_v20_m200.pkl --bowtie2db ~/Rivera_2016/biobakery/metaphlan2/db_v20/mpa_v20_m200 > ./profiled_samples/Non_QC_profiled_samples/profiled_M1_R1_metagenome.txt  


How to create a workflow in galaxy:     
https://wiki.galaxyproject.org/Learn/AdvancedWorkflow#Learn_from_an_example     


Installing galaxy locally and download extra TOOLS (check the box on the right):     
https://wiki.galaxyproject.org/Admin/GetGalaxy  
https://toolshed.g2.bx.psu.edu/     <----Tools  
    
We first downloaded a virtual environment using the following instructions on stackoverflow:   
http://stackoverflow.com/questions/14667005/understanding-virtual-environment-for-python    
Here is a list of public servers that have pipelines for de novo assembly and taxonomic/binning procedures.    
https://wiki.galaxyproject.org/PublicGalaxyServers     
Keep in mind BioMas and orione servers    
***Everytime we work we need to run galaxy:    
    $ virtualenv NAMEofVirtEnv (we only needed to do this the first time to download galaxy locally in our directory)    
    $ sh run.sh (while being in galaxy directory)  
    *Now open up chrome and enter-> http://localhost:8080  
    *This will open our local instance of galaxy.  
In order to download tools into the local galaxy server we needed to make register new admins, so what we did was go into the config directory in galaxy package and from there edited the galaxy.ini file (nano editor). Specifically we changed the "admin_user = alkhairohr@vcu.edu,kuhnsa2@mymail.vcu.edu" Now as registered administrators we can download tools and run shit.    

**Help References:**  
**Metaphylan Taxonomic PowerPoint:**
http://evomicsorg.wpengine.netdna-cdn.com/wp-content/uploads/2015/07/cfar_lab_09182015.pdf    
**This is the metaphlan tool in the galaxy repository**     
https://toolshed.g2.bx.psu.edu/     

Metagenomic analysis reference papers:   
The link below is a review for various approaches to metagenomic analyses, shutgun sequencing (our shit) is one of them.   
http://www.ncbi.nlm.nih.gov/pmc/articles/PMC4059276/  
Here is a commmonly used Pipeline for performing microbiome analysis from raw DNA sequencing data:  
http://qiime.org/   
https://www.broadinstitute.org/gatk/guide/best-practices.php


The following will be used for documentation purposes only.  
   
**3/29/16**  
Files worked with on 3/29/16: /home/voegtlylj/MouseData/HiSeq_150630_2X100/FASTQ/Project_MichaelKiflezghi/Sample_C1 From here we took R1 (left hand) and R2(right hand) and today we will run these files through FASTQgroomer, FASTQqc/FASTQtrim, and FASTQjoiner in Galaxy.

**In order to upload these large files into Galaxy**, we need to upload to a FTP server first (because the files are so large ~3.7gb per file). This is how you upload ftp files: http://screencast.g2.bx.psu.edu/quickie_17_ftp_upload/flow.html  
Basically, what we did was open up Filezilla (sftp client) and entered the following. (server: main.g2.bx.psu.edu, user: alkhairohr@vcu.edu, password: riveraisdope) and dragged/dropped files into there there appropriate location. If you still confused about the process watch the video provided above.

**General Procedure of Data Manipulation before analysis** (varies slightly, because this is protocol for RNA-seq):  
http://linus.nci.nih.gov/~brb/GalaxyDoc.pdf  
http://seqanswers.com/forums/showthread.php?t=21331  
The general procedure follows this general outline (may be due to change, the order of steps 3-5 are up to debate). The general procedure of data analysis consists of data quality control (FASTQC), read mapping alignment and assembly, differential analysis:  
1. get data (both reads, R1 and R2) into galaxy using the ftp client (Filezilla)   
2. use FASTQgroomer in Galaxy to convert FASTQ files into FASTQsanger format     
3. use FASTQjoiner to join the two reads together (R1 and R2)     
4. use FASTQqc to determine quality scores for each sequenced position   
5. use FASTQtrim to filter out any low quality sequence positions (i.e. positions 1-4)    
6. use alignment tool to align sequences  
7. use assembly tool to assemble sequences   
  
**FASTQ_groomer**  
Before we can join the paired ends we must first use FASTQ_Groomer to to convert the files into the right type (fastqsanger). We choose our datafiles we wanted to work with (C1_R1 and C2_R2), and we also choose "Sanger & Illumina 1.8+" as the input FASTQ quality score types.  

**4/5/2016**    
Files worked with on 3/29/16: enter here  

**FASTQC**  
After converting the files into the correct format (fastqsanger), we ran the two resulting files through FASTQC. FASTQC provides detailed information about the quality of the sequence reads. It graphically displays to the user whether your data has any problems that you should be aware of before proceeding any further.   
* Screenshots of **R1** FASTQC data:    
![](http://i.imgur.com/4mbClUO.png)    
![](http://i.imgur.com/J7HaG7j.png)    
![](http://i.imgur.com/2kcd4ou.png) 
![](http://i.imgur.com/KS1PZon.png)  
* Screenshots of **R2** FASTQC data:     
![](http://i.imgur.com/Y1Op0e9.png)    
![](http://i.imgur.com/PAHs086.png)   
![](http://i.imgur.com/onr3mvd.png)     
![](http://i.imgur.com/Zqo1MwV.png)    

DELETE PREVIOUS FASTAQC STUFF (Now using TRIMMOMATIC):



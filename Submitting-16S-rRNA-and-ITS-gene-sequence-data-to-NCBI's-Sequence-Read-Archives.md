<br />
This instructive provides step-to-step instructions to deposit 16S rRNA and ITS regions gene amplicon sequence data to the National Center for Biotechnology Information (NCBI).
<br />
<br />
<br />

>## Table of contents
<br />

1. [Registering to NCBI](#registering)
2. [Accessing the Sequence Read Archive (SRA)](#accessingsra)
3. [Submitting data to SRA through the Submission Wizard](#submittingwizard)
	1. [Aspects to consider before submitting data](#aspects)
	2. [Submitting data](#steps)
		1. [Step 1. Submitter](#submitter)
		2. [Step 2. General Information](#general)
		3. [Step 3. Project (BioProject) information](#bioproject)
		4. [Step 4. BioSample type](#biotype)
		5. [Step 5. BioSample attributes](#bioattributes)
			1. [Possible Errors at this step](#errors1)
		6. [Step 6. SRA Metadata](#metadata)
			1. [Recommendations to avoid common errors when submitting SRA metadata](#avoiderrors)
			2. [Submitting in new BioSamples vs. submitting to already existing ones](#newvs)
			3. [Explanation of the elements of a public display at a single SRA Sample](#elementssra)
		7. [Step 7. Files](#files)
			1. [Possible Errors or Warnings at this step](#errors2)
		8. [Step 8. Review and Submit](#review)
4. [Accessing an unfinished submission](#unfinished)
5. [Processing of the submission](#processing)
	1. [NCBI’s staff is reviewing the Project](#reviewed)
	2. [The Project has been accepted](#accepted)
		1. [Public display and searchable elements of a BioSample](#publicbiosample)
		2. [Public display and searchable elements of an SRA Experiment](#publicsra)
6. [Changing a submission](#changing)
7. [Downloading data](#downloading)
	1. [Downloading data corresponding to one accession number](#downloadingone)
	2. [Downloading data corresponding to several accession numbers](#downloadingmore)
<br />
<br />
<br />

>## Registering to NCBI <a name="registering"></a>
<br />
To register with NCBI, follow the next steps:
<br />
<br />

---
1. [**Access NCBI's homepage**](https://external.ink?to=https://www.ncbi.nlm.nih.gov/) Click ***Log in***.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/home-login.png">
<br />
<br />

____
2. A menu with several lo Login options will be displayed. You can choose whichever you prefer for setting up your account.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/login-options.png">
<br />
<br />
<br />

>## Accessing the Sequence Read Archive (SRA) <a name="accessingsra"></a>
<br />

For accessing the Sequence Read Archive (SRA), follow the next steps:
<br />
<br />
____
1. While logged in, [**Access NCBI's homepage**](https://external.ink?to=https://www.ncbi.nlm.nih.gov/).

<br />

____
2. Click ***Submit***.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/home-submit.png">
<br />
<br />

____
3. The main page of the Submission Portal will be displayed. For the occasion of the Datathon, ***write 16S rRNA*** in the search bar and ***click SRA***. 
<br />
**You should also right 16S rRNA if you are depositing ITS sequences. If your write ITS on the search bar, it will lead you to the GenBank portal, which is not suitable for submitting unassembled sequence reads**
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/portal-submit.png">
<br /> 
<br />

____
4. A webpage about the Sequence Read Archive (SRA) will be displayed. Click ***Submit***.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/sra-submit.png">
<br />
<br />
<br />

>## Submitting data to SRA Submission Wizard] <a name="submittingwizard"></a>
<br />

>### Aspects to consider before submitting data <a name="aspects"></a>
<br />

- Donor consent is usually necessary if the data comes from a human study.

- Each upload must be kept under 5 TB. If you have more, split the upload across multiple submissions.

- Submissions can be linked to the same BioProject to ensure all data are searchable with a single accession code.

- Every fastq file should be less than 100 GB in size. If compressed files are larger than 100 GB, please split them before submission.

<br />


>### Submitting data <a name="steps"></a>
<br />

This process requires several steps. To save your progress, click ***Continue***. You can review or make changes to your previous steps during submission by clicking on the preceding tabs.  

At any point after having saved your progress, you can leave NCBI and [continue the process of submission later](#unfinished). If, however, you click the ***Submit*** button at the [last step](#review), [making changes will require additional steps](#changing). 

When saving your progress, you may get *Error* or *Warning* messages. Error messages describe the Error and suggest a solution that must be corrected before you can move to the next step of your submission. On the other hand, the Warning messages attempt to prevent you from making a possible mistake and do not block you from continuing your submission. 

<br />


>#### Step 1. Submitter <a name="submitter"></a>

<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/submitter.png" width=90% height=90%>
<br />
<br />

Here, the data archiver will be asked to include professional information. We recommend using your institutional **e-mail** and writing the information of the **institution** you work for.

<br />


>#### Step 2. General Information <a name="general"></a>

<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/general-info.png" width=80% height=80%>
<br />
<br />

The **BioProject** represents the research project from which the dataset originated. The information supplied in the **BioSample** provides context to your experimental data. Every metagenome, time point, tissue type, or treatment type must have its own BioSample, but technical replicates are not unique BioSamples. If the data you submit is not linked to any previously submitted data, select **No** for the BioProject and BioSample categories in this step. 

*Note: most often, each sample will also be its own BioSample. If the samples are technical replicates, therefore, several sequences of the same ADN, they belong to the same BioSample. If unsure, it is best to have each sample be a separate BioSample.*

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/diagram.png" width=80% height=80%>
<br />
<br />

Depending on your answers at this step, the next steps would follow one of these pathways:

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/pathway-map.png" width=80% height=80%>
<br />
<br />

The default **release date** is **Release immediately following processing**, but you can select a specific date for releasing your data. If you don’t know the exact date, you can change it after finishing the submission by clicking on the [***Manage tab*** at the Submission Portal](#changing).
<br />
<br />

>#### Step 3. Project (BioProject) information<a name="bioproject"></a>
<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/bioproject-info.png" width=80% height=80%>
<br />
<br />

In the **Public description**, provide information that best describes your research, which will become the description of your BioProject. If you have an **abstract** or research summary of your research project, you should add it here. Also, we recommend that at **URL**, you add the DOI link to any publication of yours that is related to this data. 
<br />
<br />

>#### Step 4. BioSample type<a name="biotype"></a>
<br />

In this step, you would usually select a **Package** that best fits the nature of your Biosample. According to your chosen Package, the Submission Portal would supply you with a specific **attribute table** for the [next step](#bioattributes). For the Datathon we have created a customized table to homogenize the spelling of data entered in the tables. Our table was created from the table given by NCBI when selecting the specific settings shown in the following picture. First, select the package ***MIMARKS Survey related***, then, in the drop-down menu select the sample type ***soil***.

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/biosample-type-section.png" width=70% height=70%>
<br />
<br />

If your data doesn't come from the soil and you consider that our custom table lacks some categories necessary to describe your type of data; you can select the BioSample type that adjusts better to your data. Then, you can compare the columns of NCBI's table and the Datathon's custom data, and add the columns that are mandatory for the Datathon but are missing from NCBI's table. The mandatory columns are marked in green and orange on our custom table.

When you do this, please write only the "accepted values" specified at the **Key tab** of the custom table in these mandatory columns. Use the exact spelling. This way, it's possible to maintain a homogenized format for all the data shared in the Datathon.
<br />
<br />

>#### Step 5. BioSample attributes <a name="bioattributes"></a>
<br />

This step provides contextual information about your samples. 

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/biosample-attribute.png" width=80% height=80%>
<br />
<br />

For the **Datathon**, select ***Uploading a file using Excel format*** and use the following customed Excel table:
<br />
<br />

[**MIMARKS.survey.soil.5.0_Dathaton.xlsm**](https://external.ink?to=https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Datathon%20tables/) *This table contains Excel Macros, and they should be manually habilitated. For that, before opening the table, open the file's **Properties**, and in the **General** tab, tick the **Unblock box** at the **Security** section.

<br />

Please read carefully the instructions included in the excel before filling in the table. Note that to upload the table to NCBI, you must first delete the sheet named _"Key"_, and then save the file in **.xlsx** format. Keep in mind that when exporting the excel sheet it is not necessary to delete the rows with instructions.

The **sample_name** you give each sample in the attribute table will be again used at the **SRA metadata table** to link the sequence data and metadata. The sample names must be identical in both Excel files to be linked together.

If you want to include your data in MiCoDA's database please send the version of MIMARKS.survey.soil.5.0_Dathaton.xlsm, that you submitted to NCBI, to contact.micoda@gmail.com. When sending it, change the file's name to include the last name of the first three authors of the data in the following manner "Last name author 1_Last name author 2_Last name author 3_MIMARKS.survey.soil.5.0_Dathaton.xlsm", and include in the email the full name of each author and their contact emails.

<br />

>##### Possible Errors at this step <a name="errors1"></a>
<br />

***Error: Multiple BioSamples cannot have identical attributes***

<br />

**Problem**

After filling out values for attributes provided in the template, your individual BioSamples are not distinguishable by at least one or a combination of attributes.
<br />

**Solution**

Make sure the combined value of all attributes is unique for each Biological sample. Note that **sample name**, **sample title**, and **description** are not included in this check for the uniqueness of the sample's attributes. If necessary, you can add new columns that allow you to differentiate the samples. If this problem arises because of biological replicates, please add a replicate column to the sheet and record the replicate numbers to differentiate them. If, on the other hand, technical replicas are involved, they go in a single BioSample and the replicas are placed in the same row of the table used [in the SRA metadata step](#metadata).

<br />

***Error: These samples have the same Sample Names and identical attributes***

<br />

**Problem**

Less often, this Error may arise if you attempt to deposit sequences that have already been deposited to NCBI, and the Submission Portal prevents you from creating duplicates.
<br />

**Solution**

If you want to deposit new sequences to previously deposited *BioSamples*, go back to the [General Info tab](#general) and select _Yes_ to the question _Did you already register BioSamples for this data set?_. The SRA Submission Wizard will then skip the BioSample type and attributes steps. [In the SRA metadata step](#metadata), you need to sue the table [**SRA_metadata_Datathon_EN_previous biosamples.xlsm**](https://external.ink?to=https://github.com/MariaAlvBla/NCBI-Tutorial/tree/main/Datathon%20tables/Already%20uploaded%20BioSamples). In this table, the accession codes of the *BioSamples (SAMN#)* should be added to the **biosample_accession** column to link the new sequence files to the pre-existing *Biosamples*.
*This table contains Excel Macros, and they should be manually habilitated. For that, before opening the table, open the file's **Properties**, and in the **General** tab, tick the **Unblock box** at the **Security** section.
<br />
<br />

To find the accession numbers of Biosamples you already registered, go to the [Submission Portal](#accessingsra) and follow the next steps: 
<br />
<br />

____
1. Click ***My submissions***.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/portal-submissions.png">
<br />
<br />

____
2. Click ***objects*** in the BioSample section of the Project. 
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/my-submissions.png">
<br />
<br />

>#### Step 6. SRA Metadata<a name="metadata"></a>
<br />

The SRA metadata describes the technical aspects of each sequencing experiment: the sequencing libraries, preparation techniques, and the names of the data files. 

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/sra-metadata.png" width=80% height=80%>
<br />
<br />

For the **Datathon**, select ***Uploading a file using Excel format*** and use the following customed Excel table:
<br />
<br />

[**SRA_metadata_Datathon.xlsm**](https://external.ink?to=https://external.ink?to=https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Datathon%20tables/) *This table contains Excel Macros, and they should be manually habilitated. For that, before opening the table, open the file's **Properties**, and in the **General** tab, tick the **Unblock box** at the **Security** section.
<br />

Please read the instructions included in the spreadsheet carefully before filling in the values. You can only upload the tab-delimited text file version of the spreadsheet **SRA data**. If working in Excel, export that spreadsheet as a tab-delimited file. If this doesn't work, you can try uploading the Excel document after deleting the sheets that are not **SRA data** and saving the file as xslx. 

When submitting the project, the SRA **Experiment** captures the unique combination of techniques used to sequence a particular sample (i.e., each combination of **library + sequencing strategy + layout + instrument model** represents a different experiment). If two of your sequences have exactly the same values in these columns, it is a clear indication that they are technical replicates and should be in the same row.

*Note: most often, all samples within a project will be sequenced using the same combination of techniques and will thus belong to a single Experiment. The most common exception is when two gene regions (e.g., 16S rRNA and ITS) are sequenced for the same project.* 

If you want to include your data in MiCoDA's database, please send the version of SRA_metadata_Datathon.xlsx, that you submitted to NCBI, to contact.micoda@gmail.com. Before sending it, change the file's name to include the last name of the first three authors of the data in the following manner "Last name author 1_Last name author 2_Last name author 3_SRA_metadata_Datathon.xlsm", and include in the email the full name of each author and their contact emails.

<br />

>##### Recommendations to avoid common errors when submitting SRA metadata <a name="avoiderrors"></a>
<br />

- Paired-end data files (forward/reverse) must be listed together in the same **Run** (in the case of the spreadsheet in the same row) for the two files to be correctly processed as paired-end. All data files listed in a **Run** will be merged into a single **sra archive file**. Therefore, files from different samples or experiments should not be grouped in the same **Run**.

- File name(s) for the **Experiments** shouldn’t contain sensitive information because they will appear publicly on the Google and AWS clouds.

- Avoid submitting duplicated files because the Portal does not accept this, and such files may be suppressed without warning.

<br />

>##### Submitting new sequence data vs submitting new metadata to already existing ones <a name="newvs"></a>
<br />

When submitting new BioSamples, during the [BioSample attributes step](#bioattributes), a specific name for each sample is assigned in the **sample_name** column of the [**MIMARKS.survey.soil.5.0_Dathaton.xlsm**](https://external.ink?to=https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Datathon%20tables/). In the SRA Metadata step, in the [**SRA_metadata_Dathaton.xlsm** spreadsheet](https://external.ink?to=https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Datathon%20tables/), the **sample_name** must match that given to the new BioSample to link the sequence data to the metadata correctly.

If, on the other hand, you want to deposit sequences to pre-existing *BioSamples*, [in the SRA metadata step](#metadata), you must use the table [SRA_metadata_Datathon_EN_previous biosamples.xlsm](https://external.ink?to=https://github.com/MariaAlvBla/NCBI-Tutorial/tree/main/Datathon%20tables/Already%20uploaded%20BioSamples). In this table, the accession codes of the *BioSamples (SAMN#)* should be added to the biosample_accession column to link the new sequence files to the pre-existing *BioSamples*, and thus include them in the new *BioProject*. How to find the *BioSamples* access codes was explained in [step 4](#errors1).

*All of these tables contains Excel Macros, and they should be manually habilitated. For that, before opening the table, open the file's **Properties**, and in the **General** tab, tick the **Unblock box** at the **Security** section.
<br />
<br />

>##### Explanation of the elements of a public display for each Sample in the SRA<a name="elementssra"></a>
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/experiment-display-long.png">
<br />
<br />

>#### Step 7. Files <a name="files"></a>
<br />

In this step, you will upload the files listed in the [**SRA Metadata excel file**](https://external.ink?to=https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/Datathon%20tables/). Files can be compressed using gzip or bzip2 and may be submitted in a **tar** archive, but archiving and/or compressing your files is not required. Uploading zip files is not permitted. If you are uploading a tar archive, list each file name within the archive, not the archive's name.

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/uploading-files.png">
<br />
<br />

We recommend you use the ***Web browser upload via HTTP or Aspera Connect plugin*** option to upload the files unless you have more than 10 GB of data or more than 300 files to upload at once.

We recommend you select ***Autofinish submission*** once the files have been successfully uploaded. Take into consideration that depending on the size and number of files, uploading may take from several minutes to a few hours. 

Don’t forget to press ***Continue*** to save your progress. Otherwise, you would have to upload the files again.
<br />
<br />

>##### Possible Errors or Warnings at this step <a name="errors2"></a>
<br />

***Warning: You uploaded one or more extra files that are not in your Metadata table***

<br />

**Problem**

You have uploaded files not listed in your SRA Metadata template. 
<br />

**Solution**

If you do not intend to include these files in your SRA submission, click ***Continue***. All files not included in the SRA Metadata will be ignored. If you want these files in your SRA submission, return to the [SRA Metadata step](#metadata) and update their names.

<br />

***Error: Some files are missing. Upload missing files or fix metadata table***

<br />

**Problem**

The program does not find all files listed in the SRA Metadata table in your submission folder.
<br />

**Solution**

Upload files that are reported missing. Also, check that the filenames are listed in your metadata table, and make sure that the file extensions (.fq, .fastq, .sff, etc.) match those of the files you want to upload. In the latter case, go back to the [SRA Metadata tab](#metadata), delete your metadata file and upload a new one with the correct filenames. Click ***Continue***. 

<br />

***Error: File <filename> is corrupted. Please re-upload the file...***

<br />
	
**Problem**

This Error occurs either because you have corrupt files on your side or the files became corrupted during transfer. 
<br />

**Solution**
	
Re-upload the files that were reported corrupt. For this, click the ***Fix*** button and follow the instructions. The filenames must be the same. Before re-uploading,  check the files for integrity on your side. If the gzip utility reported an error,  find and upload an uncorrupted version of this file before proceeding. If the file is OK, you can re-upload it.
<br />
<br />
	
>#### Step 8. Review and Submit <a name="review"></a>
<br />
	
During this step, you can review your submission summary and ensure everything is correct. You can still return to and change any step of your submission at this stage by clicking on the corresponding tabs at the top.

<br />
	
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/submission-finished.png">
<br />
<br />
	
Click ***Submit*** when you are sure everything is correct. After submitting, future changes to the BioProject are limited or can only be achieved by contacting NCBI's service desk.
	
If, on the other hand, you want to delete the full submission, click ***Delete submission***. This is the last chance to delete the submission without emailing NCBI’s service desk.
<br />
<br />
<br />
	
>## Accessing an unfinished submission <a name="unfinished"></a>
<br />
To access an unfinished submission, follow the next steps:
<br />
<br />

---
1. While logged in, go to [**NCBI's homepage**](https://external.ink?to=https://www.ncbi.nlm.nih.gov/).
<br />

____
2. Click ***Submit***
<br />

____
3. In the Submission Portal, click on ***My submissions***.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/portal-submissions.png" width=80% height=80%>
<br />
<br />

____
4. Find the submission with the ***Unfinished Status*** that has the submission title or the **submission ID (SUB#)** you are looking for.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/unfinished-submission.png">
<br />
<br />
<br />

>## Processing  the submission<a name="processing"></a>
<br />

>### NCBI’s staff is reviewing the Project<a name="reviewed"></a>
<br />

Once submitted, your submission will be queued for automatic processing, and you will likely get feedback within 24 hours. 

If your submission were successfully registered, you would receive the following email. 

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/email-1.png">
<br />
<br />

The project number you have been given **(PRJ#)** is permanent and unique,  but it will not appear to other users until NCBI's staff has fully processed it. We kindly ask you to provide the project number for **Dathaton's database**.
<br />
<br />

>### The Project has been accepted<a name="accepted"></a>
<br />
	
After the submitted data has been processed, you will receive the following email.

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/email-2.png">
<br />
<br />

Once the BioProject has been accepted, the following information will be displayed when someone searches for your project.

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/seach-prj.png">
<br />
<br />

>#### Public display and searchable elements of a BioSample<a name="publicbiosample"></a>
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/biosample-public.png">
<br />
<br />

The **BioSample (SAMN#)** is the identifier of specific Biosamples. Clicking on ***Retrieve all samples from this project*** lets you see all the other BioSamples associated with the BioProject.
<br />
<br />

>### Public display and searchable elements of a SRA Experiment<a name="publicsra"></a>

<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/experiment-display-short.png">
<br />
<br />
	
The marked elements are:
<br />

- **Experiment (SRX#)**: identifier of instrument and library information of a specific sample (SRS#).

- **Study (SRP#)**: identifier of a study within a BioProject.

- **Sample (SRS#)**: identifier of a sample of sequence data.

- **Run (SRR#)**: identifier of the data file(s) derived from sequencing a library described by the associated Experiment.
<br />
<br />

>## Changing a submission<a name="changing"></a>
<br />

To change certain elements of a submission that was already submitted, follow the next steps:
<br />
<br />
____
1. While being logged in, go to [**NCBI's homepage**](https://external.ink?to=https://www.ncbi.nlm.nih.gov/).
<br />

____
2. Click ***Submit***
<br />

____
3. At the Submission Portal, click on ***Manage data***.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/portal-manage.png" width=80% height=80%>
<br />
<br />

____
4. Select the **BioProject (PRJNA#)** you want to update. You can filter it by BioSamples at the ***BioSample tab*** or Experiments at the ***SRA tab***. The data shown by the Data Manager can't be edited with the last two filtering options. 
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/click-manage-data.png" width=80% height=80%>
<br />
<br />

The BioProject’s managing page allows you to:
<br />
	
- ***Edit*** fields that were written during the submission.
	
- ***Add*** information that was not written during the submission.
	
- ***Edit*** most fields of the SRA Metadata. You must check the boxes for the Experiments you want to modify first.

<br />

<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/manage-data.png" width=80% height=80%>
<br />
<br />

If you want to add more data to an existing BioProject or Biosample, [create a new SRA submission](#accessingsra) and enter the accession number of the BioProject **(PRJNA#)** or the Biosample **(SAMN#)** at [step 2](#general). This will ensure that the new data is linked to an existing element.

Suppose you want to change the attributes or withdraw a BioProject or BioSample that has already been submitted and not necessarily accepted. In that case, you must contact bioprojecthelp@ncbi.nlm.nih.gov or biosamplehelp@ncbi.nlm.nih.gov for assistance updating your BioProject or BioSample submission, respectively.

After the **Run** is fully loaded, neither its files can be replaced nor filenames can be changed. You will have to submit new files in a separate submission using [existing BioProject and BioSample accessions](#general) and request withdrawal of the **Run** containing the old files.
<br />
<br />
<br />

>## Downloading data<a name="downloading"></a>	
<br />

>### Downloading data corresponding to one accession number <a name="downloadingone"></a>
<br />

As we have seen, NCBI supports the inclusion of detailed metadata when uploading data. But downloading large amounts of sequences can be somehow tricky in this portal.

To download all sequence data corresponding to a specific project or accession number, we recommend using the portal from the European Bioinformatics Institute as part of the European Molecular Biology Laboratory [**(EMBL-EBI)**](https://external.ink?to=https://www.ebi.ac.uk/). For this, you would have to follow the next steps:
<br />
<br />

____
1. Access [**EMBL-EBI's homepage**](https://external.ink?to=https://www.ebi.ac.uk/)
<br />

____
2. Write the accession code of the BioProject, BioSample, or SRA you are interested in, and click ***Search***.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/european-portal-search.png">
<br />
<br />

____
3. Scroll down and select the entry corresponding to the accession number you were looking for.
<br />

____
4. A shortened version of the metadata will be shown, as well as the files belonging to this accession number. To access the file's download option, scroll to the right at the sections with the list of files.
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/dowload-ebi.png">
<br />
<br />

____
5. Click ***Download All*** if you want to download all the **Experiments (SRR)** under this accession number. If you want to download only specific Experiments, select the corresponding check-boxes and click ***Download selected files***
<br />
<img src="https://github.com/MariaAlvBla/NCBI-Tutorial/blob/main/First%20time%20upload%20images/ebi-download-scroll.png">
<br />
<br />
	
>### Downloading data corresponding to several accession numbers<a name="downloadingmore"></a>
<br />

To download large amounts of SRA data, we recommend you use the [**SRA Toolkit**](https://external.ink?to=https://github.com/ncbi/sra-tools/wiki).


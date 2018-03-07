In this section you will be able to learn how to import datasets into PACOM. Basically a dataset in PACOM will come for a single input data file that is processed and imported. Then, in the [Comparison Project Tree](https://github.com/smdb21/PACOM/wiki/How-to-create-a-comparison-project), the individual datasets can be combined and grouped in different levels.

PACOM offers a unique interface to import a single or multiple datasets.
 
From the first window of the tool, either:
- Go to the menu *'Import data'* -> *'Go to import data*' (ALT+E), or
- Click on *'Import data'* round button.

![Figure 2](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/import/Picture2.png)  


## Importing datasets
By selecting *'Import data'* you will see the following window:

![Figure 3](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/import/Picture3.png)  

In that window, you will have to:

### 1)	Select or type a dataset folder:

This will determine the internal forlder in which your datasets will be organized. Then, at the [Comparison Project Tree](https://github.com/smdb21/PACOM/wiki/How-to-create-a-comparison-project#definition-of-a-comparison-project) creation, you will see the imported datasets organized by folders.

By clicking on the *'Sekect dataset folder'* you will see all the dataset folders already available at the tool.
***Note**: The dataset folders will be create at 'user_data/local_datasets' folder.*

### 2) Select the input data files to import:

By clicking on the *'Select input files'* button, you will be able to select one or more input data files. 
The following input data formats are currently supported: **mzIdentML files** (both v1.1.0 and v1.2.0 versions), **PRIDE XML** files, **DTASelect** output files, **XTandem XML** output file, **pepXML** files and **Table text** files (see table text specification [below]().
     
For each one of the input files a new row will added to the table below.

![Figure 7](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/import/Picture7.png)  

The input file format will be automatically inferred from the file, but we recommend to double check what is assigned in the *'File type'* column for each input file.

The column *'Valid'* will inform about whether PACOM needs some extra information or not in other columns. In case of some information is missing, the color of the row will be red and hovering on the *'Valid;* column will tell you what is happening and how to fix it.

![Figure 10](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/import/Picture10.png)  


### 3) Optionally associate a MS file (mfg or mzML) 

In order to subsequently **export a PRIDE XML file containing spectra** and MS metadata you can associate each of the input data files with mass spectrometry files (either mgf or mzML formats). 

In order to do that, after adding at least one input file, click on *'Associate MS file'* button (or double click on the column *'Assoc MS file'* of the corresponding input file) and select the MS file from your file system. Then, you will have to specify its format in the corresponding cell of the *'Assoc MS file type'* column.

Then, you will have to also associate some **extra metadata** about the mass spectrometry process, by selecting or creating a new MS Metadata template. To edit or create new MS Metadata templates, click on [*'Manage MS metadata'*](https://github.com/smdb21/PACOM/wiki/The-mass-spectrometry-metadata-editor) button.

***Note**: The associated MS file would be the corresponding mgf or mzML that was use to search the data in the search engine. The idea is that in a well formed PRIDE XML file, the PSMs will be linked to the corresponding spectra and so, the references to the spectra found in the input file will have to match the spectrum identifiers found in the MS file.*
***Note ''**: You willl be able to create a PRIDE XML without spectra in any case, whether you associate an MS file or not in this stage.*

 ### 4)	Click on *'Import data'* button:

Once you click on the input files have been selected and target project has been selected or typed (for new ones), the user can run the data import process by clicking on *'Import data'* button.
If some MS metadata template is selected for the import process, the tool will show a window indicating which MS information will be used. If some information is missing, it will appear on red font (as we explained before).

At the end of the process, if everything went well, the new datasets will be imported and the tool will ask the user if wants to open the new file location with the system explorer:

![Figure 9](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/import/Picture9.png)  

***Note**: Depending on the file size, it will take more time to parse it and import it. However it shouldn't be too much.*

## Importing multiple datasets with Batch import:

Batch import mode will allow you to import multiple datasets at once, which is specially useful when having a lot of different experiments and different replicates so you don't want to select the file and click on import for every single dataset. 

By selecting 'Batch Import data' you will see the following window:

![Figure 12](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/import/Picture12.png)  

In that window, you will have to select a ***batch file***. A batch file is a text tab-separated file that defines importing jobs, that will be serially executed.  
### Batch file syntax:
The batch file is a very simple text file with certain ***keywords*** for defining the information that is needed for importing a dataset into PACOM. A full explanation of the syntax of the batch file is also available in PACOM by clicking on the big question mark. 

The available keywords are:
 - **START**: Defines the beginning of an importing job. It is **followed by a number**, as identifier of the job.
 - **PROJECT**: Defines the name of the project in which the dataset will be stored.  It is **followed by the name of the project**. Remember that the project is just a way to organize the imported datasets. A folder with that name will be created under the folder *'user_data/local_datasets/'*. This keyword is mandatory per impor job.
 - One of the following *Input types*: ***MZIDENTML***, ***MZML***, ***DTASELECT***, ***XTANDEM***, ***PRIDE***, ***PEPXML***, ***MGF***, **followed by the FULL path** of the input file or a relative path to the application folder. At least one of this keywords is mandatory per impor job.
 - **METADATA**: Defines the name of the MS metadata template to use in the importing job. It is **followed by the name of the metadata template**. This keyword is optional. 
 - **END**: Defines the end of an importing job.

***Note**: Each keyword is specified in a new line.*
***Note 2**: The keywords and the values are separated by a **TAB** . That is the most common issue that makes a batch import file to not be valid. Since spaces are allowed in the names, the user MUST use TAB for separating the keyword and the value.*
***Note 3**: Any line starting by ' **#** ' symbol will be ignored.*

#### Examples of batch import files:

Simpler example for importing 3 DTASelect files":
```Text
START	1
DTASELECT	Z:\path_to_dtaselect
PROJECT	my_project
END

START	2
DTASELECT	Z:\path_to_dtaselect2
PROJECT	my_project
END

START	3
DTASELECT	Z:\path_to_dtaselect3
PROJECT	my_project
END
```
Example for importing 2 mzIdentML files together with the MGF files used in the search that generated them plus some mass spectrometry metadata previously created as described above:
```Text
START	1
MGF	c:\path_to_MGF_1.mgf
MZIDENTML	c:\path_to_mzIdentml_1.mzident.xml
PROJECT	project_name
METADATA	miape_ms_metadata_template_name	
END

START	2
MGF	c:\path_to_MGF_2.mgf
MZIDENTML	c:\path_to_mzIdentml_2.mzident.xml
PROJECT	project_name
METADATA	miape_ms_metadata_template_name	
END
```

Once you have your batch import file you can load it in the tool and it will be validated. 
Try the file ***'Batch_Import_example_input_files.txt'*** that is included in the package that will load fours different example files!!  
If everything is ok, you will see a queue of dataset import jobs as: 

![Figure 13](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/import/Picture13.png)  

Then you can start all jobs at once by clicking on '*Start batch import*' button or just start the individual jobs you want by clicking on the individual '*start*' button.
By clicking on '*Start batch import*' button, the first importing job in the queue will start:

![Figure 14](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/import/Picture14.png)  

After finishing it, the second will automatically start. 

![Figure 15](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/import/Picture15.png)  

Until the last job is finished:

![Figure 16](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/import/Picture16.png)  

Once any job is finished, you will have some buttons to go to the generated datasets files:

![Figure 17](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/import/Picture17.png)  

***Note:** the MS dataset button will be only enabled if you created a MS dataset with that job.*

## Table text input file format

In case of the table text files, they will be plain text files in which the values are separated by a separator (TAB, COMMA, SEMICOLON or COLON). You will have to specify the separator from the corresponding column in the table of import tasks. The input file will have several columns and they can be in any order, but they must have certain predefined headers in order to be recognized. 

The following **header names** are allowed at the first row:
     -  **ACC** (mandatory) Column containing protein accessions. Any type of accession is valid, but some features will be only available in case of having UniprotKB accessions. It may contain several accessions in the same cell of the table, as long as they are separated by other type of symbol among: *TAB, COMMA, SEMICOLON or COLON* (and different than the separator of columns)."
     -  **SEQ**: (mandatory) Column containing peptide sequences. They may contain modifications strings inserted in the sequence such as *SEQUE(+80.02)NCE*.
     -  **PSMID**: (optional) Column containing an identifier for the PSM, so that rows with the same PSMID will be referring to the same PSM assigned to a different protein. If not provided, each row in the table will be considered as a new PSM.
     -  **Z**: (optional) Column containing the peptide charge state, which should be a positive integer.
     -  **MZ**: (optional) Column containing the precursor mass, which should be a real number. 
     -  **RT**: (optional) Column containing the retention time of the peptide, which should be a real number.
     -  **any other header name**: (optional) will be recognized as a **new score** associated to the PSM, and values in that column should be real numbers. Here the user could insert any value, being a score or not, that want to evaluate looking to its distribution and looking how its value change between datasets for the same peptide.
     -  Lines starting by **'#'** will be ignored.
---
(1) [Guidelines for reporting the use of mass spectrometry in proteomics.
Taylor CF, Binz PA, Aebersold R, Affolter M, Barkovich R, Deutsch EW, Horn DM, H?hmer A, Kussmann M, Lilley K, Macht M, Mann M, M?ller D, Neubert TA, Nickson J, Patterson SD, Raso R, Resing K, Seymour SL, Tsugita A, Xenarios I, Zeng R, Julian RK Jr.
Nat Biotechnol. 2008 Aug;26(8):860-1. doi: 10.1038/nbt0808-860.](https://www.ncbi.nlm.nih.gov/pubmed/18688232)
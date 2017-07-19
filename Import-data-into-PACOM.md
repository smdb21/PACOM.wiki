## Importing data into PACOM

One you have launched the tool you will see an image like this one:

![Figure 1](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/import/Picture1.png)  

At the same time, PACOM will automatically load some resources needed for running it, which will appear in the black command window behind.

***Note:** The black window behind is usefull in case some error is experienced, so you can take the exception trace from the log on the window and report it to your system administrator or the PACOM developer.  
    
  
To import datasets into the system, there are two options under the menu ?Import data?:
-	Go to import data (ALT+E)
-	Go to batch import data (ALT+B)

![Figure 2](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/import/Picture2.png)  


### Importing dataset (one by one)
By selecting ?Import data? you will see the following window:

![Figure 3](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/import/Picture3.png)  

In that window, you will have to:

1)	Select one option from the ?Input type? or ?Input type + MS data file?:
![Figure 10](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/import/Picture10.png)  
 
    a.	**mzIdentML**: creates a dataset from a mzIdentML file. Both v1.1.0 and v1.2.0 versions of the standard are supported.
    b.	**PRIDE XML**:  creates a dataset from a PRIDE XML file. 
    c.	**DTASelect**: creates a dataset from the output of the DTASelect software.
    d.	**XTandem XML**: creates a dataset from the output file of the XTandem search engine.
    e.  **Table text file**: a table in a text file in which the values are separated by a separator (TAB, COMMA, SEMICOLON or COLON).
    f.	**mzIdentML + mgf**: creates a dataset from the mzIdentML file and links the MGF file to it. With this option, the user can then create a complete PRIDE XML file containing the spectra and the identifications as long as it includes some Mass Spectrometry metadata.
	g.	**mzIdentML + mzML**: creates a dataset from the mzIdentML file and links the mzML file to it. With this option, the user can then create a complete PRIDE XML file containing the spectra and the identifications. Optionally, the user can complete the Mass Mass Spectrometry metadata extracted from the mzML by editing it in the ?Mass Spectrometry metadata (for PRIDE export)? option.
	h.	**XTandem XML + mgf**: creates a dataset from the XTandem XML file and links the MGF file to it. With this option, the user can then create a complete PRIDE XML file containing the spectra and the identifications as long as it includes some Mass Spectrometry metadata.
	i.	**DTASelect + mgf**: creates a dataset from the DTASelect file and links the MGF file to it. With this option, the user can then create a complete PRIDE XML file containing the spectra and the identifications as long as it includes some Mass Spectrometry metadata.


2)	 Type of processing:
?	Multi-core processing.
?	Non-multi-core processing.

3)	Select the input file (or files) you want to import. Depending on the Input type option, you will have to select one or two files of certain formats (types).

4)	Select or give a name for the project. PACOM copies the input files and stores the created datasets into a folder inside of the ?user_data\local_datasets\project_name? where ?project_name? is the name of the project given in this window. All datasets created under the same project will be appear under the same folder when creating the inspection project.

5)	Mass Spectrometry metadata editor: In case of selecting one of the options under the ?Input type + MS data file?, that is mzIdentML+mgf, mzIdentML+mzML, XTandem XML + mgf or DTASelect + mgf, you can complement the mass spectrometry metadata with the mass spectrometry metadata editor. With it, some Mass Spectrometry metadata can be introduced in a set of forms and can be saved as template for its use in further datasets. The metadata templates combo box will show any MS metadata information that the user has previously saved. For the first time, the combo box will be empty and a new template can be created clicking on the ?Edit? button:

![Figure 4](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/import/Picture4.png)  

The metadata editor will be opened and you will see the different sections of the metadata, based on the Mass Spectrometry MIAPE (Minimum Information About a Proteomics Experiment) specifications:
![Figure 5](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/import/Picture5.png)  

You will be able to jump to any of the metadata sections by clicking on the buttons in ?MIAPE MS Section?.
After filling the information that you want to include, click on ?Save? after assigning a name to the template on ?Configuration name?. Click on ?Save and close? to save the template and close the MS metadata editor.

After closing the MS metadata editor, a new option will be selected on the combo box, and the metadata template information will be showed just below:
![Figure 6](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/import/Picture6.png)  

All MS metadata templates are stored in the system under the ?user_data\ms_metadata_templates? folder.
If some information required for a ProteomeXchange submission is missing, the section will be highlighted with red color:

![Figure 7](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/import/Picture7.png)  

That information will be missed in the PRIDE XML that you can generate at the end of the workflow. However, you should take into account that a ProteomeXchange submission using PRIDE XML files into the PRIDE EBI repository is not recommended and you rather be use the standard mzIdentML for that. So, in summary, the tool offers a way to create PRIDE XML files that are MIAPE-compliant, but its use for a ProteomeXchange submission is now deprecated.

6)	Import data button: the process will start by clicking on it.

Once input files have been selected and target project has been selected or typed (for new ones), the user can run the data import process by clicking on ?Import data? control.
If MS metadata information should be included in the process, the tool will show a window indicating which MS information will be used. If some information is missing, it will appear on red font (as we explained before).


![Figure 8](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/import/Picture8.png)  
If the user agrees with the MIAPE MS metadata information, click on ?Yes? option and the files will be imported into the system.
At the end of the process, the new MIAPE documents will be displayed in a new browser window.

![Figure 9](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/import/Picture9.png)  

Depending on the file size, it will take more time to parse it and import it. However it shouldn?t be too much time. As an example, importing a mzIdentML of around 50 Mb, containing 2,000 proteins, 15,000 peptides and 28,000 PSMs takes around 70 seconds.


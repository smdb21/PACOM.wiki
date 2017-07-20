 - [[General options|Comparing inspecting and filtering data#general-options]]
 - [[General options|Comparing inspecting and filtering data#data-comparison-and-inspection-charts]]

## General options 
Once the user defines / loads the comparison project and then clicks on *'Save project and Finish'* button, a new  dialog is shown. 

![Figure 1](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/comparison/Picture1.png)  

In this dialog the user will be able to select some options such as:
-	The **minimum peptide sequence length** that will be considered in the analysis.
-	**Group proteins at level 0**: Whether the protein grouping algorithm, [PAnalyzer](https://www.ncbi.nlm.nih.gov/pubmed/23126499), is also applied at level 0 or not. If this option is selected, the proteins (protein groups) shown in the level 0, will be resulting from the regrouping of all peptides in the comparison project. However, if this option is not selected, level 0 will collect, but not regroup, all the protein groups coming from the level 1 nodes of the project. 

For a better understanding of the *'Group proteins at level 0'* option, lets look to an example with the *PME6_Reanalysis* dataset. In the next figure, you can see the difference between selecting the option or not. At the left you can see how by not selecting the grouping at level 0 we see that similar protein groups are present in the aggregated total dataset of the project. However, when we enable the grouping at level 0, we can see at the right how the proteins get rearranged and only one group containing the protein *A0M8Q6* is present. The rest of the proteins where regrouped into different groups down in the list.

![Figure 2](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/comparison/Picture2.png)  

## Data comparison and Inspection charts

After closing this dialog, the user will go to the **'Data Comparison and Inspection Charts'** window:

![Figure 3](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/comparison/Picture3.png)  

The tool now is reading all the datasets included in the comparison project. This can take some seconds, depending on the size of the datasets.

After the comparison project is loaded, the PSM / Peptides / Peptides (diff by z) / Proteins chart will appear by default:

![Figure 4](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/comparison/Picture4.png)  

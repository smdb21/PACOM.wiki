 - [[General options|Comparing inspecting and filtering data#general-options]]
 - [[Data comparison and inspections charts|Comparing inspecting and filtering data#data-comparison-and-inspection-charts]]
 - [[General information|Comparing inspecting and filtering data#general-information]]
 - [[Comparison level|Comparing inspecting and filtering data#comparison-level]]
 - [[Peptide counting|Comparing inspecting and filtering data#peptide-counting]]
 - [[Chart additonal options|Comparing inspecting and filtering data#chart-additional-options]]
 - [[Chart customizations|Comparing inspecting and filtering data#chart-customizations]]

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

The *'Data Comparison and Inspection Charts'* view contains several panels:
### General information:
This panel shows general information about the current type of chart, number of proteins and peptides, total FDR, etc?
 
![Figure 5](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/comparison/Picture5.png)  

### Comparison level: 
This combo-box, available for most of the chart types allows to compare the data between different levels of aggregation:
   - **One single data series (level 0)**: The charts will show a single data series corresponding to the aggregated dataset in the level 0 node.
   - **One data series per level 1**: The charts will show a data series per each one of the level 1 nodes that are present in the comparison project.
   - **One data series per level 2**: The charts will show a data series per each one of the level 2 nodes that are present in the comparison project.
   - **One separate chart per level 1**: PACOM will generate a different chart per level 1 node, each one showing data from its respective level 2 nodes datasets.
  
![Figure 6](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/comparison/Picture6.png)  
 
As an example, using a comparison project that compares 6 experiments in triplicates, that is, 6 *level 1* nodes with 3 *level 2* nodes each, we can see in the next figure the difference on selecting the different *'Comparison level'* options:
 
![Figure 7](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/comparison/Picture7.png)  

### Peptide counting
If ***'distinguish mod. and unmod. peptides'*** option is selected, peptides with the same sequence, but containing different PTM, will be considered as different peptides. If it is not enabled, PTMs are not taken into account to differentiate peptides with the same sequence.

![Figure 8](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/comparison/Picture8.png)  

### Chart additional options:
This panel shows the different options that usually have each chart type.

![Figure 9](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/comparison/Picture9.png)  

### Chart customization:
Every chart (except the venn diagrams) is customizable by opening the customization chart menu by **right clicking** on the surface of the chart. Axis ranges, axis labels, axis ticks, background colors, font type and size, titles...are all customizable: 

![Figure 10](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/comparison/Picture10.png)  



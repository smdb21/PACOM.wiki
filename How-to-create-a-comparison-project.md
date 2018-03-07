 - [[Definition of a comparison project|How to create a comparison project#definition-of-a-comparison-project]]
   - [[Add datasets to the comparison project|How to create a comparison project#add-datasets-to-the-comparison-project]]
   - [[Edit node names in the comparison project|How to create a comparison project#edit-node-names-in-the-comparison-project]]
   - [[Remove nodes in the comparison project|How to create a comparison project#remove-nodes-in-the-comparison-project]]
 - [[Save a comparison project|How to create a comparison project#save-a-comparison-project]]
 - [[Load a comparison project|How to create a comparison project#load-a-comparison-project]]
 - [[Delete a comparison project|How to create a comparison project#delete-a-comparison-project]]


In the main menu, there is another option called *'Inspect data'* (or *Alt+I*). This module in the tool will allow you to inspect a lot of qualitative aspects of your datasets integrating data and performing different visual comparison by generating charts.

![Figure 1](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture1.png)  

***Note**: Alternatively you can select one of the available example projects and skip this step*

![Figure 10](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture10.png)  

## Definition of a comparison project
In order to inspect or compare multiple datasets, after importing them you have to define a **comparison project**. The comparison project is composed by several datasets organized in a **hierarchical tree**. The tree has 3 levels and you will have to group your datasets as you want, depending on how do you want the data to be compared and aggregated. The levels are:
 -	level 0 or the root of the comparison tree,
 -	level 1, where several level 2 nodes are aggregated,
 -	and level 2, where usually contains 1 dataset but it can aggregate more than one.

![Figure 2](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture2.png)  

***Note:** If you are interested on creating a PRIDE XML file in the last step of the workflow, you may want to know that PACOM will create a PRIDE XML file per level 1 node, compiling all the data defined under each level 1 node.*

The window that allows you to create the comparison project is shown in the next figure in which the tree in the left (1) will automatically load all the datasets that are imported. The tree in the center (2) is the actual *Comparison Project Tree* you have to define and it can be edited directly by **clicking on each node** or using the controls in the right side. Previously saved comparison projects can be loaded and deleted in the combo box (3).

![Figure 3](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture3.png)  

### Add datasets to the comparison project
In order to add a dataset into the comparison project, just **double click on the dataset** in the imported datasets tree and it will be automatically added to the *Comparison Project Tree* under the node that is currently selected (or new nodes will be automatically generated as needed).

![Figure 4](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture4.png)  

If the user double clicks on a dataset folder on the imported datasets tree, the whole set of datasets belonging to that folder will be added to the *Comparison Project Tree*:

![Figure 5](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture5.png)  

***Note:** The names of the level 2 nodes in the comparison project are automatically created by the '***label generator template***'. The number will automatically increase everytime you add a new dataset in your comparison project. 

![Figure 6](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture6.png)  

Each dataset will be added into new nodes at *'level 2'* in the *Comparison Project Tree*. Each one contains a list of peptides and proteins. If you add more than one dataset into a single *'level 2'* node (by selecting it and then double clicking on one dataset), like this:

![Figure 7](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture7.png)  

all the protein/peptide lists pending to that node will be merged in a single dataset (*replicate 4* in this case).

In the same way, the comparison at level 1 will be done over a list of peptides and proteins as the result of merging all the peptides and proteins of the level 2 nodes pending to each level 1 ones.

### Edit node names in the comparison project
The names of the nodes in the *Comparison Project Tree* will be the names of the data series shown in the graphs generated in the [next step of the workflow](https://github.com/smdb21/PACOM/wiki/Data-comparison-and-inspection-charts). 
In order to edit the names of the nodes, just double click on them and change the name.  
![Figure 11](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture11.png)  

### Remove nodes in the comparison project
To remove nodes in the *Comparison Project Tree*, just select the node you want to delete and either *press DEL key* or click on *'Delete selected node'* button.
![Figure 12](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture12.png)  
You can also clear the entire project by clicking on *'Clear Project tree'*.

## Save a comparison project

After to define the comparison project, the user can save it just clicking on *'Save project'* button.

![Figure 8](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture8.png)  

## Load a comparison project

By default, an example dataset is available to test the tool, the *'PME6_Reanalysis'* in the combobox.
In order to load a comparison project, just select it from the *'Saved projects'* combobox and click on *'Load'* button.

![Figure 9](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture9.png)  

## Delete a comparison project

For deleting a comparison project, just select it from the *'Saved projects'* combobox and click on *'delete'* button.
You can also manually delete the project by going into the *user_data/projects/'* folder and deleting the file with name of the project that you want to delete.
 - [[Definition of a comparison project|How to create a comparison project#definition-of-a-comparison-project]]
 - [[Save a comparison project|How to create a comparison project#save-a-comparison-project]]
 - [[Load a comparison project|How to create a comparison project#load-a-comparison-project]]
 - [[Delete a comparison project|How to create a comparison project#delete-a-comparison-project]]


In the main menu, there is another option called *'Inspect data'* (or *Alt+I*). This module in the tool will allow you to inspect a lot of qualitative aspects of your datasets integrating data and performing different visual comparison by generating charts.

![Figure 1](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture1.png)  

### Alternatively you can select one of the available example projects and skip this step 

![Figure 10](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture10.png)  

## Definition of a comparison project
In order to inspect or compare multiple datasets, after importing them you have to define a **comparison project**. The comparison project is composed by several datasets organized in a **hierarchical tree**. The tree has 3 levels and you will have to group your datasets as you want, depending on how do you want the data to be compared and aggregated. The levels are:
 -	level 0 or 'experiment list level';
 -	level 1 or 'experiment level';
 -	and level 2 or 'fraction/band/replicate level'.

![Figure 2](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture2.png)  

***Note:** Although we have labeled here the levels as experiment list, experiment and fraction/band/replicate levels, it is up to the user which datasets are in each level and what is the meaning of each of the nodes in the comparison project tree.*

***Note 2:** If you are interested on creating a PRIDE XML file in the last step of the workflow, you may want to know that PACOM will create a PRIDE XML file per level 1 node, compiling all the data defined under each level 1 node.*

The window that allows you to create the comparison project is shown in the next figure in which the tree in the left (1) will automatically load all the datasets that the user imported. The tree in the center (2) is the actual comparison project you have to define and it can be edited by using the controls in the right side (3). Previously saved comparison projects can be loaded and deleted in the combo box (4).

![Figure 3](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture3.png)  

In order to add a dataset into the comparison project, just double click on the dataset in the imported datasets tree and it will be automatically added to the comparison project tree under the node that is currently selected (if there is not any node selected, a new node at level 1 will be created).

![Figure 4](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture4.png)  

If the user double clicks on a project node on the imported datasets tree, the whole set of datasets belonging to that project will be added to the comparison project:

![Figure 5](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture5.png)  

***Note:** The names of the level 2 nodes in the comparison project are automatically created by the '***label generator template***'. The number will automatically increase everytime you add a new dataset in your comparison project. 

![Figure 6](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture6.png)  

Each dataset will be added into new nodes at *'level 2'* in the comparison project tree. Each one contains a list of peptides and proteins. If we add more than one dataset into a single *'level 2'* node (by selecting it and then double clicking on one dataset), like this:

![Figure 7](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture7.png)  

all the protein/peptide lists pending to that node will be merged in a single dataset (*replicate 4* in this case).

In the same way, the comparison at level 1 will be done over a list of peptides and proteins as the result of merging all the peptides and proteins of the level 2 nodes pending to each level 1 ones.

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
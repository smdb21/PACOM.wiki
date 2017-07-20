In the main menu, there is another option called *'Data inspection'* (or *Alt+I*). This module in the tool will allow you to inspect a lot of qualitative aspects of your datasets integrating data and performing different visual comparison by generating charts.

![Figure 1](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture1.png)  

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

***Note:** The names of the level 2 nodes in the comparison project are automatically created by the '**label generator template**'. The number will automatically increase everytime you add a new dataset in your comparison project. 

![Figure 6](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/inspection/Picture6.png)  


## How to start

### Where can I download it?
The latest version of the tool, as well as the source code, can be downloaded from here: [http://sealion.scripps.edu:8080/hudson/job/PACOM-no-examples/lastSuccessfulBuild/artifact/PACom/target/](http://sealion.scripps.edu:8080/hudson/job/PACOM-no-examples/lastSuccessfulBuild/artifact/PACom/target/)
However, this other link will provide you the latest version of the tool including a dataset as example, ready to be loaded by the user: [http://sealion.scripps.edu:8080/hudson/job/PACOM_with_examples/lastSuccessfulBuild/artifact/PACom/target/](http://sealion.scripps.edu:8080/hudson/job/PACOM_with_examples/lastSuccessfulBuild/artifact/PACom/target/)

### How to install it?
Download the zip file and decompress it in your local system.

It will generate the following files:

![Figure 1](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/howtostart/Figure1.png)  
 
***Important note***: If you are updating PACOM to a newer version, decompress it to **THE SAME** folder, and **OVERRIDE** all files. It is recommended to extract the file using the option ?extract here?, which will create a folder called ?PACom?, which will be the same over new versions.

### User data folders:
Some data is locally stored by PACom. It will be located at the *?user_data?* folder, and inside that folder, it will appear the following subfolders (some of them will be created after using the tool somehow):

 - *curated_exps*: where curated experiments are saved (see ?Using curated experiments to save resources? section).
 - *local_datasets*: where all the input datasets are stored. (see ?Importing datasets? section).
 - *miape_ms_metadata*: where the Mass Spectrometry metadata templates are stored (see 'Add mass spectrometry metadata' section).
 - *projects*: where the comparison projects are stored.


### How to run it?
For Windows systems:
 - double click on the file ?START_win_XGb.bat? where X is the amount of RAM memory that you want to use for the program. 
For Linux or MAC OS:
 - run the file ?START_mac_linux_XGb.sh?.

***Note**: for experienced users, the .bat or .sh files can be edited in order to launch PACom with a custom amount of memory*.
***Note**: some systems don?t allow to run the tool using the original .bat files. This is because wildcard ?*? is not allowed for starting the Java Virtual Machine. In that case, edit the bat file and replace ?*? symbol with the current version of the tool.*

Using a windows machine, you may not be able to see the file extensions if your Windows system is not configured to show them. It is ok. Just use the *START_**win**_** file you want.

Other issue that may happen using a Windows machine is that the system doesn?t trust the program. You just should click on *'more info'*:

 ![Figure 2](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/howtostart/Figure2.png)
 
 and then click on *'run anyway'*
  ![Figure 3](https://raw.githubusercontent.com/wiki/smdb21/PACOM/img/howtostart/Figure3.png)

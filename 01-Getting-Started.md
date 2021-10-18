
## Installation of COMPAS FEA 1

01. Install Rhino and Abaqus
You find Rhino and Abaqus are to be installed according to the instructions for 


> **NOTE**: In order to allow ANSYS APDL to access User defined Materials, you must select the option `ANSYS Customization Files` during the installation of ANSYS APDL

01. Open the `advanced system settings` on your computer (you may need admin rights). Then click on `Environment Variables`.<br> <br> 
[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/CMM-Usermat/Installation%20proceedere/advanced%20system%20setting.jpg">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/CMM-Usermat/Installation%20proceedere/advanced%20system%20setting.jpg)

02. Under `System variables` click on `new`. <br> <br> 
[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/CMM-Usermat/Installation%20proceedere/Environment%20Variables.jpg">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/CMM-Usermat/Installation%20proceedere/Environment%20Variables.jpg)

03. Type in the name of the variable `ANS_USER_PATH` and the value of the variable is C:\Program Files\ANSYS Inc\vXXX\ansys\bin\winx64 (XXX stands for the installed version of ANSYS APDL, e.g. 192 for the version 19.2). Then confirm everything with `OK`. <br> <br>
[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/CMM-Usermat/Installation%20proceedere/New%20System%20Variable.jpg">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/CMM-Usermat/Installation%20proceedere/New%20System%20Variable.jpg)

04. Copy the `usermatLib.dll` in the folder C:\Program Files\ANSYS Inc\vXXX\ansys\bin\winx64 on your computer. The configuration is now complete.

## Simple example
More to come soon...





## Requirements
To work with COMPAS FEA 1 you need the following software:
* Compas and Compas FEA 1
* Abaqus
* Rhino

> **NOTE**: An official guide for working with COMPAS and COMPAS FEA 1 can be found under the following [Link](https://compas.dev/compas_fea/latest/).

## Installation of Compas and Compas FEA 1

01. Download [Anaconda for CPython distribution](https://www.anaconda.com/distribution/). Execute the .exe file and follow the instructions.<br> <br>
[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.1.png
">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.1.png)


02. During the installation setup, the option Add Anaconda to my PATH environment variable must be selected. Then continue the installation process. <br> <br>
[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.2.png
">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.2.png)

03. Open the Anaconda Prompt via the search field in the Windows symbol as administrator. <br> <br>
[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.3.png
">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.3.png)

04. Enter curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py in anaconda prompt and confirm with [Enter]. Then enter python get-pip.py and confirm again with [Enter]. Now the current version of the package management program pip is downloaded or an update of an existing version is carried out. <br> <br>
[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.4.png
">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.4.png)

05. Then enter python and confirm with [Enter], which shows the currently installed version of Py-thon. Now enter import numpy and press [Enter]. Then enter numpy.version.version and confirm again with [Enter]. If the package is installed, the corresponding version is displayed. The same check can be carried out for the SciPy package (see picture below). The two packages are usually installed directly with the Anacon-da distribution from steps 1 and 2. If a package or both packages are not available, they can be installed in the same way as in step 4. <br> <br>
[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.5.png
">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.5.png)

06. Optional features eshPy, Vtk, PyQt5, and PyOpenGl. Open the Anaconda prompt as described in step 3. To install the MeshPy, Vtk, PyQt5 and PyOpenGl packages, enter the following commands and confirm with [Enter]: conda install –c conda-forge meshpy, conda install –c conda-forge vtk, conda install –c anaconda pyqt, conda install –c anaconda pyopengl 

07. Download COMPAS and COMPAS FEA 1. Download the compas main library and the add on for compas related to FEA from this [Link] (https://github.com/compas-dev). <br> <br>
[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.6.png
">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.6.png)

08. For both clone or download the Zip file. Save and unzip the files on your computer.<br> <br>
[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.7.png
">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.7.png)

09. Install COMPAS. Open Anaconda Prompt (as administrator) and type in  conda config --add channels conda-forge and confirm with Enter. Then enter conda install COMPAS and again confirm with [Enter]. Compas will now be installed. <br> <br>
[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.8.png
">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.8.png)

10. Add the src folder to the PYTHONPATH. In the extended system properties click on Environment Variables and define a new system variable with New. Enter PYTHONPATH as the name variable and the directory of the src folder from the compas_fea package as the value variable. The folder src can be found in the corresponding directory in which the package (compas_fea) is stored. Then confirm everything with [OK] <br> <br>
[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.9.png
">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.9.png)

11. Add the src Folger to the Pythonscript Folder in Rhino. Open Rhino. Under Tools → PythonScript → Edit (the Rhino Python Editor will open). <br> <br>
[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.10.png
">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.10.png)

12. In the Rhino Python Editor under Tools → Options, open the Python options and use the Add to search path button to select the src folder from the directory in which the compas package is stored. Repeat the same for the folder src from the compas_fea package. <br> <br> 
[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.11.png
">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.11.png)

## Example
A few example can be found under the following [Link](https://compas.dev/compas_fea/latest/examples.html). In the following the instaalltion proceedere will be tested using the example [mesh_strip](https://compas.dev/compas_fea/latest/examples/mesh_strip_rhino.html). 

01. Open Rhino and go to File → Import.  <br> <br>
[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.12.png
">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.12.png)

02. Navigate to the data folder in your compas_fea folder and open the file mesh_strip.3dm.<br> <br>
[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.13.png
">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.13.png)

03. Delete the Layers step_load-um and step_load-smises. <br> <br>
[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.14.png
">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.14.png)

04. Got to Tools → PythonScript → Edit to open the Rhino Python Edirot <br> <br>
[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.15.png
">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.15.png)

05. Open the Python file mesh_strip_rhino.py in the examples folder in your compas_fea folder.  <br> <br>
[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.16.png
">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.16.png)

06. Klick the play button (Start Debugging). The analysis start. If everything works fine the layers step_load-um and step_load-smises will occur in the layer list. <br> <br>
[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.17.png
">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.17.png)





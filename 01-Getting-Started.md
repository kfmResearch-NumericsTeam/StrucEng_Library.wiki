
## Requirements
To work with COMPAS FEA 1 you need the following software:
* Abaqus
* Rhino

## Installation

01. Download [Anaconda for CPython distribution](https://www.anaconda.com/distribution/). Execute the .exe file and follow the instructions.
[<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.1.png
">](https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/Compas/Installation/1.1.png)


02. During the installation setup, the option Add Anaconda to my PATH environment variable must be selected. Then continue the installation process. 
BILD 1.2

03. Open the Anaconda Prompt via the search field in the Windows symbol as administrator. 
BIDL 1.3
Enter curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py in anaconda prompt and confirm with [Enter]. Then enter python get-pip.py and confirm again with [Enter]. Now the current version of the package management program pip is downloaded or an update of an existing version is carried out. 
BILD 1.4
Then enter python and confirm with [Enter], which shows the currently installed version of Py-thon. Now enter import numpy and press [Enter]. Then enter numpy.version.version and confirm again with [Enter]. If the package is installed, the corresponding version is displayed. The same check can be carried out for the SciPy package (see picture below). The two packages are usually installed directly with the Anacon-da distribution from steps 1 and 2. If a package or both packages are not available, they can be installed in the same way as in step 4. 
BIld 1.5

04. Optional features eshPy, Vtk, PyQt5, and PyOpenGl
Open the Anaconda prompt as described in step 3. To install the MeshPy, Vtk, PyQt5 and PyOpenGl packages, enter the following commands and confirm with [Enter]:

* conda install –c conda-forge meshpy
* conda install –c conda-forge vtk
* conda install –c anaconda pyqt
* conda install –c anaconda pyopengl 

05. Download COMPAS and COMPAS FEA 1
Download the compas main library and the add on for compas related to FEA from this [Link] (https://github.com/compas-dev). 
BILD 1.6
For both clone or download the Zip file. Save and unzip the files on your computer.
BILD 1.7

06. Install COMPAS
Open Anaconda Prompt (as administrator) and type in  conda config --add channels conda-forge and confirm with Enter. Then enter conda install COMPAS
and again confirm with [Enter]. Compas will now be installed.
BILD 1.8

07. Add the src folder to the PYTHONPATH
In the extended system properties click on Environment Variables and define a new system variable with New. Enter PYTHONPATH as the name variable and the directory of the src folder from the compas_fea package as the value variable. The folder src can be found in the corresponding directory in which the package (compas_fea) is stored. Then confirm everything with [OK] 
BILD 1.9

08. Add the src Folger to the Pythonscript Folder in Rhino
Open Rhino. Under Tools → PythonScript → Edit (the Rhino Python Editor will open)
BILD 1.10
In the Rhino Python Editor under Tools → Options, open the Python options and use the Add to search path button to select the src folder from the directory in which the compas package is stored. Repeat the same for the folder src from the compas_fea package 
BILD 1.11

## Example





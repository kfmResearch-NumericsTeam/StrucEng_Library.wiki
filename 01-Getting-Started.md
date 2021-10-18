
## Requirements
To work with COMPAS FEA 1 you need the following software:
* Abaqus
* Rhino

## Installation

01. Download [Anaconda for CPython distribution](https://www.anaconda.com/distribution/). Execute the .exe file and follow the instructions.
BILD 1.1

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

* **conda install –c conda-forge meshpy
* **conda install –c conda-forge vtk
* **conda install –c anaconda pyqt
* **conda install –c anaconda pyopengl 
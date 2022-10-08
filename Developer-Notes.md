# Structure

## Compas and compas fea structure
See compas.dev and [Compas](compas.dev) and [Compas FEA](compas.dev/comnpas_fea) for more details and descriptions of functionalities, functions and workflows.

<img src="https://github.com/kfmResearch-NumericsTeam/auxiliary/blob/main/Figures/StrucEng_Lib/Ablaufschema.png">

## Backende Ansys MAPDL
This section shows how the backend Ansys MAPD is implemented in the Compas FEA framework. The following functions (red in figure 1) are add to the Compas FEA package (Remark: Do not change or adjust other functions from compas FEA)

### Main Control file (`ansys_sel.py`)
This file mainly includes in sequence the following three processes (functions), wich are called by the Strucutre object from Compas FEA package:

* Write the native input file for ANSYS MAPDL with the method `.input_generate`
* Send the input file to ANSYS MAPDL solver for analysis with method `.launch_process`
* Extract the data from the analysis restults and return them back to the structure.results from Compas FEA package with the method `.extract_data`

In the following sections, this three processes are described in detail.

### Write the native input file (`.input_generate`)
... coming soon ...

#### Heading 
... coming soon ... method `heading.py`


#### Nodes
... coming soon ... method `nodes.py`


#### Set
... coming soon ... method `set.py`


#### Elements
... coming soon ... method `elements.py`


#### Sets
... coming soon ... method `sets.py`


#### Materials
... coming soon ... method `materials.py`


#### Boundary Conditions
... coming soon ... method `bcs.py`


#### Steps
... coming soon ... method `steps.py`

#### Results
... coming soon ... method `results.py`

### Send the input file (`.launch_process`)
... coming soon ...

### Extract the data and return them (`.extract_data`)3
... coming soon ...







... descrpition coming soon ...


- description of the specific functions of the backend Ansys MAPDL

## StrucEng_Lib
- description of the specific functions of the StrucEng_Lib


# Change log 
 
## v0.0.0
- Bullet
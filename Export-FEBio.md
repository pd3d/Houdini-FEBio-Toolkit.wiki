_[Houdini 18.0](https://www.sidefx.com/docs/houdini/index.html) > [Nodes](https://www.sidefx.com/docs/houdini/nodes/index.html) > [Geometry Nodes](https://www.sidefx.com/docs/houdini/nodes/sop/index.html) > [Houdini DICOM Toolset](https://github.com/pd3d/Houdini-FEBio-Toolkit/wiki)_
# Export FEBio
_Create .feb file and run FEBio on the output_

**On This Page**
* Overview
* Parameters

## Overview
This node creates an output .feb file and runs the FEBio2 command on it to cook the simulation. This is the node where you will notice any errors that might not have shown up until this point when setting up materials, boundary conditions, and loads. 

First, the node uses the HouBio python module to create an FEBio object using the input geometry and the attributes created by the upstream nodes.

> Note: This node should be the last node in your chain of materials, boundary conditions, and loads, anything added after this node will not be processed unless you add another export node.

After it creates the .feb file, it will run the febio2 command on the file triggering tetgen to create the output .log and .xplt files in the process. (The .log and .feb files generated here can be used later to import the data back into Houdini. 

## Parameters
File Parameters:

|Parameter|Description|
|---:|:---|
|File|The location/name of the feb file to generate|

Steps Parameters:

|Parameter|Description|
|---:|:---|
|Type|the type of FEA being performed|
|Time Steps|The number if steps to be performed|
|Step Size|The initial time step size|
|Max Step Size|The longest duration of a time step|
|Min Step Size|The shortest duration of a time step|
|Auto time stepper|Not Used (preserved here for future implementation)|
|Use Must Points|Not Used (preserved here for future implementation)|
|Max Retries|Not Used (preserved here for future implementation)|
|Optimal Iterations|Optimal number of iterations|
|Cutback|Not Used (preserved here for future implementation)|
|Displacement Tolerance|convergence tolerance on displacement|
|Energy Tolerance|Convergence tolerance on energy|
|Residual Tolerance|Convergence tolerance on residual |
|Line Search Tolerance|Convergence tolerance on line search|
|Minimum Residual|Sets minimal value for residual tolerance|
|Quasi-Newton Method|Quasi-Newton update method|
|Spectral Radius|Not Used (preserved here for future implementation)|
|Max Reformations|Max number of stiffness reformations|
|Max Updates|Max number of BFGS/Broyden stiffness updates|
|Reform on Diverge|Flag for reforming stiffness matrix when the solution diverges|
|Reform Each Timestep|Flag for reforming stiffness matrix each time step|
|Plot Stride|Not Used (preserved here for future implementation)|

Plotfile Parameters:
The plotfile parameters is a list of check boxes that determine whether or not the corresponding attribute will be written to the plotfile. Many of these parameters are not currently implemented, the ones that are are listed in the table below, the others are not yet implemented.

|Parameter|Description|
|---:|:---|
|Displacement|Enables the displacement parameter in the plotfile|
|Stress|Enables the stress parameter in the plotfile|


Logfile Parameters:
The logfile parameters control which elements will be exported to the logfile, and can be read in by Houdini on import. Each parameter has a string field that accepts a semicolon delimited list of parameters to be exported. For a full disambiguation of how the logfile works, reference the [FEBio Documentation.](https://help.febio.org/FEBio/FEBio_um_2_9/FEBio_um_2-9-Subsection-3.17.1.html#toc-Subsection-3.17.1) 
The node variables include the x, y, and z location variables by default, and they should not be included. Additionally, the rigid body variables have not yet been implmented. Variables options are listed below.


|Parameter|Description|
|---:|:---|
|Node Variables|Semicolon delimited list of [Node Variables](https://help.febio.org/FEBio/FEBio_um_2_9/FEBio_um_2-9-3.17.1.1.html#toc-Subsubsection-3.17.1.1) to be exported|
|Element Variables|Semicolon delimited list of [Element Variables](https://help.febio.org/FEBio/FEBio_um_2_9/FEBio_um_2-9-3.17.1.2.html#toc-Subsubsection-3.17.1.2) to be exported|
|Rigid Body Variables|Semicolon delimited list of [Rigid Body Variables](https://help.febio.org/FEBio/FEBio_um_2_9/FEBio_um_2-9-3.17.1.3.html#toc-Subsubsection-3.17.1.3) to be exported|


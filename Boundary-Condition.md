_[Houdini 18.0](https://www.sidefx.com/docs/houdini/index.html) > [Nodes](https://www.sidefx.com/docs/houdini/nodes/index.html) > [Geometry Nodes](https://www.sidefx.com/docs/houdini/nodes/sop/index.html) > [Houdini DICOM Toolset](https://github.com/pd3d/Houdini-FEBio-Toolkit/wiki)_
# Boundary condition
_Adds an attribute representing a FEBio boundary condition_


**On This Page**
* Overview
* Boundary Conditions
   * String Description
* Parameters
   * Fixed
   * Prescribed
* In Progress

## Overview
This node takes the input geometry and parameters and creates adds to a global attribute list that describes the boundary conditions for the FEBio simulation. The boundary condition list attribute is a list of strings which each describe a boundary condition. The the attribute is a semicolon delimited list of properties that are interpreted by the exporter when they are parsed into xml.

## Boundary Conditions
This section contains the explanations for each currently implemented boundary condition and the parameters associated with them.

### Fixed Displacement
A Fixed displacement will hold a set of nodes along whichever axis is specified, while allowing them to flow freely along other axes. Locking the one axis perpendicular to the face made up by the node group is often called a symmetry plane.

#### String Description
`fix;[axes];[group]`

Axes is a comma delimited list of the axes constrained by the boundary condition (e.g., x,y,z)

***

### Prescribed Displacement
A prescribed displacement will drag a set of nodes along a selected axis driven by a curve defined on the node itself.

#### String Description
`prescribe;[axis];[group];[scale];[relative];[load curve id]`

#### Load Curves
The load curve id references the index in an other parameter this node will modify. Like the parameter for boundary conditions, the parameter for load curves is a list of strings that describes the curves. The curve parameter is described as follows: 

`[point location 1],[point value 1];...[poiont location x],[point value x]` 

The curve can have an arbitrary number of points (but at least one)

>NOTE: While FEBio supports three types of curves we have currently only implemented smooth curves in Houdini.

## Parameters

Universal:

|Parameters|Descriptions|
|---:|:---|
|BC Type|A menu allowing the user to select which type of boundary condition they want to add |

Fixed:

|Parameters|Descriptions|
|---:|:---|
|Axes|A multi-box allowing the user to choose the axes to effect the simulation|
|Group|A drop down menu where the user selects which group the boundary will be applied to.|

> Note: the selected group must be a unique point group or the simulation will fail.

Prescribed:

|Parameters|Descriptions|
|---:|:---|
|Degree of Freedom|The axis along which the nodes will be displaced|
|Scale|A scale factor applied to the load curve for the boundary|
|relative|Whether or not the displacement is relative|
|Group|A drop down menu where the user selects which group the boundary will be applied to.|
|Load Ramp|The displacement curve that the boundary will follow over time.|

## In Progress
Improvement goals:
* Implement more boundary conditions
* Improve boundary condition setup
* Implement more load curve types
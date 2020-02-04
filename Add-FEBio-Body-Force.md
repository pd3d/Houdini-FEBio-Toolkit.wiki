_[Houdini 18.0](https://www.sidefx.com/docs/houdini/index.html) > [Nodes](https://www.sidefx.com/docs/houdini/nodes/index.html) > [Geometry Nodes](https://www.sidefx.com/docs/houdini/nodes/sop/index.html) > [Houdini DICOM Toolset](https://github.com/pd3d/Houdini-FEBio-Toolkit/wiki)_
# ADD FEBio Body Force
_Adds an attribute representing a FEBio Body Force_

**On This Page**
* Overview
* Parameters
* In Progress

## Overview
body forces are forces that are applied to elements constantly or over a duration of time. This node takes in the geometry and a collection of parameters and creates or adds to a detail attribute that describes each body force in the simulation. The forces are defined by a magnitude on each axis, then driven by load curves over the duration of the simulation.

### String Description
`<group>;<x force>;<y force>;<z force>;<x load curve>;<y load curve>;<z load curve>`

### Load Curves
The load curve id references the index in an other parameter this node will modify. Like the parameter for boundary conditions, the parameter for load curves is a list of strings that describes the curves. The curve parameter is described as follows: 

`[point location 1],[point value 1];...[point location x],[point value x]` 

The curve can have an arbitrary number of points (but at least one)

>NOTE: While FEBio supports three types of curves we have currently only implemented smooth curves in Houdini.


## Parameters
|Parameter|Description|
|---:|:---|
|Group|The element group that the force will be applied to|
|Force|A vector containing the magnitude of the force along each axis|
|X Curve|The curve multiplier for the force in the X Direction over the duration of the simulation|
|Y Curve|The curve multiplier for the force in the Y Direction over the duration of the simulation|
|Z Curve|The curve multiplier for the force in the Z Direction over the duration of the simulation|

> Note: If the group selected is not a primitive group the simulation will fail

## In Progress
* Implementing more types of Body Forces/Loads
* Implement more load curve types
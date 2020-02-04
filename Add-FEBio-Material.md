_[Houdini 18.0](https://www.sidefx.com/docs/houdini/index.html) > [Nodes](https://www.sidefx.com/docs/houdini/nodes/index.html) > [Geometry Nodes](https://www.sidefx.com/docs/houdini/nodes/sop/index.html) > [Houdini DICOM Toolset](https://github.com/pd3d/Houdini-FEBio-Toolkit/wiki)_
# Add FEBio Material
_Adds an attribute representing an FEBio material_

**On This Page**
  * Overview
  * Material Types
    * String Description
  * Parameters
  * In-Progress

## Overview
This node creates a new list attribute on the detail level, that describes a FE material to be added to the simulation. The material attribute is a list of string values that each describe a separate material, including the material parameters, and what group the material is assigned to. 

## Material Types
This section describes all of the material types currently supported by the Houdini plugin.

### Isotropic Elastic
An isotropic elastic material is a material that has uniform mechanical properties across all, and has the ability to stretch and retract elastically. 

#### String description
`<ID>;<Name>;Isotropic Elastic;<Density>;<Young's Modulus>;<Poisson's Ratio>;<Element Group>`

## Parameters
Universal:

|Parameter|Description|
|---:|:---|
|Name|A name for the material|
|Group|The primitive group the material will be applied to|
|Type|The Type of material to be assigned|

> Note: Not specifying a group of primitives here will cause the simulation to fail

Isotropic Elastic:

|Parameter|Description|
|---:|:---|
|Density|The density of the material|
|Young's Modulus|The Young's Modulus of the material|
|Poisson's Ratio|The Poisson's Ratio of the material|

## In Progress
* Adding more materials support

# Pre Requisites
This section explains how to install the python libraries required to run the HouBio nodes.

## Houdini Requirements
0. Install the latest version of [Houdini](https://www.sidefx.com/download/)

   > **NOTE:** The EXTET toolkit was developed using *Houdini 18.0.287*

   > ***IF*** You (the user) do not have *administrator privileges* for the system;
   
   1.    _Change the installation path from `C:\Program Files\...` to `C:\Apps\...`_

## FEBio Requirements
In order to _run_ FEBio from Houdini, FEBio must be installed and accessible from the command line. In order to do this, it is recommended that you follow the instruction on the FEBio documentation about installing their software. This documentation can be found [here](https://febio.org/knowledgebase/)

You will know that FEBio is accessible from the command line if you open up a command prompt and can run `febio2` without error.

> This toolkit was developed using FEBio version 2.9.1. Compatibility with other versions of FEBio is not guaranteed.
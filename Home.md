#Overview

The Lunar Illumination Simulation Toolbox (LIST) is a set of MATLAB scripts that facilitate simulation of lighting conditions on and above the Lunar surface. These scripts and functions are predominately MATLAB-based, though some effectively serve as an interface between MATLAB and Blender, an open-source computer graphics software suite.

**NOTE**: Full use of this toolbox requires prior installation of both MATLAB and Blender.

## Modules
There are currently six modules included in LIST. Brief descriptions of these are provided below:

1. Terrain 3D Model Generation  
Convert raw terrain coordinate data into a processed 3D model.  

2. Synthetic Imagery Generation  
Generate "birds eye view" imagery of a region of terrain for a sequence of sun positions.  

3. Horizon Method Illumination Simulation  
Compare horizon line with sun path for locations.  

4. Placement Search  
Identify location or set of locations that maximize sunlight availability.  

5. Placement Height Analysis  
Assess how sunlight availability changes with height above ground level for locations.  

6. Projection Coverage Analysis  
Generate various line-of-sight maps for locations.

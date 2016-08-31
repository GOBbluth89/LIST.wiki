# Setup / Installation:
1. Install MATLAB  
2. Install Blender  
    a. The Blender installer can be downloaded here: https://www.blender.org/download/  
    b. LIST assumes that Blender is installed in the default directory: C:\Program Files\Blender Foundation\Blender\blender.exe  
    c. If a custom install location is selected, the installation location needs to be changed in \LIST\source\module_2\blender_path.m  


#Module 1: Terrain 3D Model Generation

1. Start MATLAB, browse for and set \LIST\ as the working directory  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/set_workspace.png)

2. In the Command Window, enter “run M1_terrain_3d_model_generation”  

3. Specify a project folder name. This directory will be created in \LIST\, and generated data will be stored here.

3. Select a CSV file containing raw terrain coordinate data. For more information, see [[downloading-terrain-data]]. (An example CSV file for the Lunar south pole is included in \coordinate_data\EXAMPLE_south_pole.csv)  

4. If you have already imported data from this CSV file, you will be asked if you’d like to re-import the data or use the previously-saved import.  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/previous_import.png)

5. If this is your first time importing data from the selected CSV file, you will be asked how many lines to skip between importing values. If you want to import the full dataset, enter 0. If you only want to import every 10th coordinate, for example, enter 9.  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/skip_lines.png)

6. Once the data has been loaded or imported, you will be shown a preview of the terrain data and asked whether or not you wish to remove spurious data from the set.  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/continue_cleaning.png)

7. If you choose to clean spurious data, the region will either be processed as a whole or in a series of tiles. Figures will show a visualization of the cleaning process.  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/cleaning_process.png)

8. After each cleaning pass, an updated preview of the terrain data is shown, and the option to perform another cleaning pass is given. Successive data cleaning passes reduce the threshold by which spurious data points are identified.  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/stop_cleaning.png)

9. When no further data cleaning is desired, a 3D STL model is created along with a text file describing the center latitude and longitude of the model (this is used in Module 2).  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/center_lat_long.png)

10. The created STL is stored in \LIST\[project name] and can be opened with your 3D model viewer of choice (shown here is the built-in viewer in Windows 10).  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/stl_view.png)



#Module 2:

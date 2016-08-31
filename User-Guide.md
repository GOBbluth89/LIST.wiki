# Setup / Installation:
1. Install MATLAB  
2. Install Blender  
    a. The Blender installer can be downloaded here: https://www.blender.org/download/  
    b. LIST assumes that Blender is installed in the default directory: C:\Program Files\Blender Foundation\Blender\blender.exe  
    c. If a custom install location is selected, the installation location needs to be changed in \LIST\source\module_2\blender_path.m  


# Sections
1. [Module 1: Terrain 3D Model Generation](#module-1-terrain-3d-model-generation)  
2. [Module 2: Synthetic Imagery Generation](#module-2-synthetic-imagery-generation)  
3. [Module 3: Horizon Method Illumination Simulation](#module-3-horizon-method-illumination-simulation)  
4. [Module 4: Location Search](#module-4-location-search)  
5. [Module 5: Height Analysis](#module-5-height-analysis)  
6. [Module 6: Projection Coverage Analysis](#module-6-projection-coverage-analysis)



# Module 1: Terrain 3D Model Generation

The purpose of this module is to convert raw LOLA coordinate data for a given lunar region into a clean 3D model. The raw coordinate data is expected to contain latitude, longitude, and radius values, and it can be obtained from the Lunar Orbital Data Explorer, which is part of the PDS Geosciences Node run by Washington University in St. Louis (http://ode.rsl.wustl.edu/moon/). The module allows one to import a specified fraction of the raw coordinate data. This is done by importing every nth row in the input CSV file. The raw coordinate data is then converted to a regularly spaced mesh, which allows for computation of the Laplacian of the surface. This in turn allows for identification and removal of spurious data points from the original raw coordinate data. Depending on the number of coordinates contained in the dataset, the region may be split into tiles when removing spurious data. The cleaned coordinate data is then saved as an STL 3D model.

##Workflow:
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



#Module 2: Synthetic Imagery Generation  

This module allows one to generate synthetic imagery of a lunar region using real sun position data. The inputs are an STL 3D model (preferably one generated using Module 1) and ephemeris data for the sun. This ephemeris data is obtainable from the JPL HORIZONS system (http://ssd.jpl.nasa.gov/horizons.cgi). Substitute the latitude and longitude values at the center of the 3D terrain model (contained in a text file of the same name), and set the time span to your desired range and step size. Note that positive latitude is North, and positive longitude is East. The downloaded .txt file should be renamed to something descriptive and moved to the LIST "ephemeris_data" directory. A Blender scene is created and stored in the "blender" directory, and rendered images are stored in a directory named after the loaded STL 3D terrain model within the "blender" directory.

##Workflow:
1. Start MATLAB, browse for and set \LIST\ as the working directory (see Module 1 Workflow)

2. In the Command Window, enter “run M2_synthetic_imagery_generation”  

3. Specify an existing project folder name. The STL file in this directory will be used, and additional data will be stored here.

3. Select a .txt file containing Solar ephemeris data. For additional information, see [[downloading-ephemeris-data]] (An example file containing ephemeris data is included in \LIST\ephemeris_data\EXAMPLE_south_pole.txt)

4. Specify a square region of interest by clicking on two opposite corners of the region you are interested in imaging. 
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/region_of_interest.png)

5. Rendered images are stored in \LIST\[project name]\synthetic_imagery
https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/synthetic_imagery.png

6. Some example imagery is shown here. Note that these were generated using fairly low coordinate resolution data (imported every ~40th line in Module 1).
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/synthetic_image1.png)  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/synthetic_image.png)



# Module 3: Horizon Method Illumination Simulation

This module enables illumination simulation using a horizon method. In this case, rather than taking a “bird’s eye view” approach to illumination analysis, an observer is positioned at some location at or above ground level, and an artificial panorama is drawn of the local horizon line. Once the horizon geometry is known, comparison with the relative sun path gives information as to whether or not the observer can see the sun.  

## Workflow
1. Start MATLAB, browse for and set \LIST\ as the working directory (see Module 1 Workflow)  

2. In the Command Window, enter “run M3_horizon_method_analysis”

3. Specify an existing project folder name. Terrain data from Module 1 stored in this directory will be used, and additional data will be stored here.

3. Select a .txt file containing Solar ephemeris data. For additional information, see [[downloading-ephemeris-data]] (An example file containing ephemeris data is included in \LIST\ephemeris_data\EXAMPLE_south_pole.txt)

5. Specify location(s) at which to perform illumination simulation.
    a. Left-click on a ground location you want to analyze.  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/set_location.png)  
    b. Enter the observer height above ground level for this location (in meters) and press OK.  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/set_height.png)  
    c. Continue adding locations in this way or continue.  

6. A figure showing the sun path vs local horizon, as well as some illumination data (illumination percentage, max number of time steps consecutively in dark or light) will be shown:  
    a. Example output for a single location:  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/horizon_view.png)  
    b. Example output for a set of locations:  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/horizon_view_set.png)



# Module 4: Location Search  

This module is focused on identifying combinations of locations in a given region that maximize the percentage of time that at least one location in the set can see the sun. This module uses the synthetic imagery generated using Module 2. The user specifies a directory of images and follows prompts to designate a search region and to specify the max number of locations to consider. Working down through the most frequently illuminated pixels in the image set, a set cover algorithm is used to find sets of locations that best complement one another to maximize sunlight availability. Given a starting location, the location is found that is most frequently illuminated with the first location is dark. The next point is the location that is most frequently illuminated while the first two points are both dark, and so on, until at least one location in the set is always illuminated, or until there are no additional locations that would increase the combined illumination percentage of the set.  

## Workflow:

1. Start MATLAB, browse for and set \LIST\ as the working directory (see Module 1 Workflow)  

2. In the Command Window, enter “run M4_placement_search”

3. Specify an existing project folder name. Imagery generated using Module 2 and stored in this directory will be used, and additional data will be stored here.

4. Click two opposite corners defining the rectangular region that you wish to search. The search region you selected will be shown, and you’ll have the option to proceed or re-select. *Note: do not allow search region to extend beyond terrain in image.*  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/set_search_region.png)

5. Specify the max number of locations to include in each set that is evaluated.  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/max_locations.png)

6. Specify the max number of sets to evaluate.  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/number_of_sets.png)

7. The placement search displays status information including which set it is evaluating, showing the current placement locations and corresponding illumination percentage.  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/placement_search.png)

8. When completed, figures show the location combination set that maximizes combined illumination, as well as the combined illumination percentages of all sets evaluated. The image frame pixel coordinates are displayed for the set that maximized combined illumination, and its corresponding illumination percentage is given.  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/placement_search_output.png)




# Module 5: Height Analysis

This module takes a set of locations and incrementally increases in the height of the locations in the set until either a max height limit is reached, or until the combined illumination percentage of the set reaches 100%. Data is logged while incrementing height, and plots are generated that show how combined illumination percentage changes with height. This is useful for assessing the trade-off between height above ground level and illumination percentage.  

## Workflow:

1. Start MATLAB, browse for and set \LIST\ as the working directory (see Module 1 Workflow)  

2. In the Command Window, enter “run M5_placement_height_analysis”

3. Specify an existing project folder name. Terrain data in this directory will be used, and additional data will be stored here.

3. Select a .txt file containing Solar ephemeris data. For additional information, see [[downloading-ephemeris-data]] (An example file containing ephemeris data is included in \LIST\ephemeris_data\EXAMPLE_south_pole.txt)

5. The module will iteratively increase the height of the locations above ground level until at least one location in the set can see the sun at all times included in the loaded ephemeris data.  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/horizon_generation.png)  

7. Upon completion, the final height will be displayed, and a figures will be generated showing how the illumination percentage changed with height, and what the sun path looks like relative to the horizon at the reported height.  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/image075.png)






# Module 6: Projection Coverage Analysis

This module is intended to answer two questions. First, given a set of solar reflector locations and heights, where can sunlight be redirected? Second, is there a region into which sunlight can be continuously redirected? This module answers these questions by first generating line of sight (LOS) maps for every reflector position in the given set. Given some reflector diameter size, the influence of distance-based falloff is then computed for each of these LOS maps, and a combined power projection figure is generated. The corresponding “energy oasis” is then determined—this is the region that can benefit from redirected sunlight from all reflectors in the set.


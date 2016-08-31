# Sections
1. [Module 1: Terrain 3D Model Generation](#module-1-terrain-3d-model-generation)  
2. [Module 2: Synthetic Imagery Generation](#module-2-synthetic-imagery-generation)  
3. [Module 3: Horizon Method Illumination Simulation](#module-3-horizon-method-illumination-simulation)  
4. [Module 4: Location Search](#module-4-location-search)  
5. [Module 5: Height Analysis](#module-5-height-analysis)  
6. [Module 6: Projection Coverage Analysis](#module-6-projection-coverage-analysis)


# Module 1: Terrain 3D Model Generation

M1_terrain_3d_model_generation starts by asking the user for the CSV file to import. If data has previously been imported with this filename, the user has the option to either read in that data or re-import the data. If importing data, the user has to specify the number of lines to skip between importing coordinate points. The imported lat/long/radius (LLR) data is then saved as a .mat file. The LLR data is then transformed into XYZ coordinate data centered on the middle latitude and longitude point and oriented with Z up. +Y is in the direction of 0 azimuth. The user then has the option to remove spurious data points, which can be done in a series of tiles if the dataset contains greater than 10,000 coordinates. This cleaning process can be repeated several times until no spurious data is visible in the terrain model preview. Once done with cleaning, the cleaned XYZ coordinates are saved to a .mat file, and an STL 3D model is exported.

	
- nol = **number_of_lines**(filename,pathname) returns the number of lines in the given file

        filename: name of CSV file
        pathname: location of CSV file
        nol: number of lines contained in file


- [lat,long,radius] = **import_coordinates**(filename,pathname) imports coordinate points from CSV file, skipping a user-input number of lines between imported coordinates

    This function expects the CSV file to be unmodified from its original form downloaded from the lunar ODE website. If changed, ‘formatSpec’ will need to be modified accordingly to match the formatting of each row in the file, ‘header_lines’ will need to be modified to match the number of header lines to skip, and the definition of ‘C’ will need to be changed to correspond to the columns corresponding to latitude, longitude, and radius.

        filename: name of file
        pathname: location of file
        lat: latitude values contained in coordinate data
        long: longitude values contained in coordinate data
        radius: radius values contained in coordinate data (km LOLA default)


- [x,y,z,lat_c,long_c] = **llr2xyz**(lat,long,radius,lunar_radius,viz) converts lat/long/radius data to XYZ coordinate data centered on the middle lat/long (lat_c,long_c) point of the coordinate data and oriented such that the center of the terrain is facing "up" in the z direction (+Y is 0 azimuth)

    This function converts LLR data into XYZ coordinates. Normally, these XYZ coordinates would be in a MCMF (moon-centered, moon-fixed) inertial reference frame, which would capture the orientation of the terrain relative to the center of the moon. For example, terrain on the equator would appear to be on its side, and terrain at the south pole would appear to be upside down. To make the XYZ coordinates always show the terrain so Z is in the up direction, the MCMF data is rotated based on the center point latitude and longitude. The resulting axes are then rotated such that “up” is in the Z direction. This method is unable to capture lunar flattening – modification would be required to capture that in the terrain data. This does account, however, for spherical curvature of the moon in the terrain data. The resulting XYZ coordinate data is given in kilometers, centered on the mean latitude and longitude of the data. Z output data is given relative to the spherical surface of the moon.

        lat: latitude values contained in coordinate data
        long: longitude values contained in coordinate data
        radius: radius values contained in coordinate data (km)
        lunar_radius: equatorial radius of moon (m)
        viz: turns visualization on or off (1 or 0)
        x, y, z: converted coordinates (km) (z is relative to equatorial radius)
        lat_c, long_c: center latitude and longitude of region (origin location)



- [x_clean,y_clean,z_clean] = **xyz_clean**(x,y,z,viz) removes spurious coordinate data from the input x/y/z data set. This is done by converting the raw coordinate data to a mesh, computing the laplacian of the surface, identifying outlying points, and removing the coordinates closest to the outlying mesh coordinates.

    The process of this function is to first fit a regularly-spaced mesh to the irregularly-spaced x/y/z coordinate data. The resolution of this mesh is determined by the number of coordinate points. The mesh approximation allows one to compute the laplacian of the surface, which is useful for identifying spurious coordinates. These are identified as any point greater than 10-sigma from the mean of the laplacian. These identified ‘bad’ coordinate points are located in the mesh. To remove the corresponding coordinates from the raw coordinate data, the coordinate located in closest proximity with each spurious mesh coordinate is removed from the list of raw coordinates.

        x, y, z: coordinate data
        viz: turns visualization on or off (1 or 0)
        x_clean, y_clean, z_clean: coordinate data minus spurious data


- [x_clean,y_clean,z_clean] = **xyz_clean_tiles(x,y,z,sections,viz)** removes spurious data points from a given set of XYZ coordinates one tile at a time. The region is split into sections^2 sections.

    This function splits a region of XYZ coordinate data into tiles, removes spurious data in each tile using ‘xyz_clean’, and then stitches together the resulting cleaned tiles.

        x, y, z: coordinate data
        sections: total number of sections is sections^2 (sections = 3 gives 3x3 grid of tiles)
        viz: turns visualization on or off (1 or 0)
        x_clean, y_clean, z_clean: coordinate data minus spurious data


- **terrain_viz**(x,y,z) plots the surface described by the input coordinate data
	
        x, y, z: coordinate data





# Module 2: Synthetic Imagery Generation

M2_synthetic_imagery_generation first asks for the user for the unedited ephemeris data text file downloaded from JPL HORIZONS and the corresponding STL model of the terrain. A .dat file is then created that contains the ephemeris data within the text file minus the header and footer information. The XYZ coordinate data corresponding to the selected STL file is then loaded to determine camera and lamp positioning. Essentially, the lamp and camera objects created in the Blender scene need to be placed above the imported terrain surface, and the camera field of view is set such that the entire region of terrain is shown in the resulting synthetic imagery. A Blender scene is generated that contains the imported STL file, a camera, and a light source. The light source is set to projected uniform light in a single direction. Keyframes specifying the orientation of the light source are set based on the loaded ephemeris data. The Blender scene is saved in the ‘blender’ directory under the same name as the loaded STL file. Synthetic imagery is then created by opening the created Blender scene and rendering every frame in the animation. These images are saved to a directory within ‘blender’ of the same name as the STL file.

Note that all Blender actions happen in the background. Interaction between MATLAB and Blender is accomplished by generating and executing Windows DOS commands in MATLAB that open Blender and run certain Python scripts.


- [eph_data_name] = **extract_ephemeris**(eph_filename, eph_pathname) removes the header and footer information from the provided JPL HORIZONS ephemeris txt file and saves it to a new text file. The combined path and name of the saved dat file is returned as data_name.

    This function opens the unedited ephemeris data text file and searches for the ‘start’ and ‘end’ points of the ephemeris data: “$$SOE” and “$$EOE”. Everything between these delimiters is copied and saved to a .dat file in the same directory as the ephemeris text file. The name of the dat file is based on the name of the ephemeris text file and returned by the function.

        eph_filename: name of unedited ephemeris text file
        eph_pathname: path name of unedited ephemeris text file
        eph_data_name: combined path and file name of generated ephemeris .dat file


- [save_name] = **blender_create_scene**(stl_pathname, stl_filename, eph_name, camera_height, orth_scale) Creates blender scene, importing STL file, positioning camera, and creating lamp object that follows ephemeris data. Scene save name is returned.

    This function interfaces between MATLAB and a Blender Python script. A DOS command is generated in parts for opening blender, opening the default Blender scene, and calling a Python script that initializes a scene. Additionally, the DOS command includes arguments that are used within the Python script. The arguments being passed to the Python script here are the path/name of the STL file, the path/name to use for saving the created scene, the path/name of the ephemeris data file, the height at which to place the camera and lamp objects, and the orthographic scale to use for the camera to ensure that the full terrain model is rendered in the synthetic imagery.

        stl_pathname: path location of STL 3D model file
        stl_filename: filename of STL 3D model file
        eph_name: combined path/filename of ephemeris data
        camera_height: height at which to place the camera object (and lamp object)
        orth_scale: orthographic scale for camera object to ensure all terrain is visible in imagery

		
- initialize_scene.py – **initialize_scene**(argv) initializes Blender scene, importing STL model, moving and configuring camera and lamp objects, assigning ephemeris data to lamp object, and saving scene to file

    This is a python script that is run within Blender. The script first reads in the arguments (argv) included in the DOS command generated by the MATLAP function ‘blender_create_scene’. These arguments are as follows [stl_name, save_name, eph_name, cam_height, orth_scale]. Since the default Blender scene is opened, this script deletes the default Cube object before importing the specified STL file. Note that the Blender units here are based on the STL file – for STL files generated using Module 1, the Blender units will therefore be in kilometers. Once the STL is imported, the camera object is positioned above the center of the terrain, looking downward. The camera height is adjusted such that it is above the terrain, it is set to orthographic mode to eliminate perspective distortion, its resolution is set to 1920x1920 (which creates 960x960) images, and it’s orthographic scale is set to the max width or height of the terrain STL to ensure that the full region is included in the synthetic imagery. The lamp object is then placed above the center of the terrain surface and set to ‘sun’ mode, in which light is uniformly projected in one direction. The ‘energy’ setting is changed to ensure contrast between illuminated and shadowed terrain regions. Once the lamp object is configured, rotation keyframes are then generated for it, simulating the movement of the sun. A single keyframe is created for each data point included in the ephemeris data file, and the final frame is set as the end point of the animation. The scene is then saved to the ‘blender’ directory.


- **blender_render_imagery**(scene_name, img_dir_name) opens blender scene, renders imagery, and saves images to specified directory

    This function acts as the interface between MATLAB and a simple python script. A DOS command is generated and executed that opens Blender, loads the specified scene file, and runs a python script renders imagery. A single argument is passed via the DOS command: the directory in which to save the generated imagery.

        scene_name: combined path/name of Blender scene to open and render
        img_dir_name: path name in which to save generated imagery


- render_imagery.py – **render_imagery**(argv) sets the output file directory and renders all frames in the Blender scene animation

    This is a python script that is run within Blender. A single argument is read from the DOS command that contains the desired directory in which to save the rendered images. All frames in the animation (start frame to end frame) are then rendered.




# Module 3: Horizon Method Illumination Simulation

“M3_horizon_method_analysis” starts by asking the user for ephemeris data and terrain coordinate data. The ephemeris and terrain data is imported, and the elevation of the sun is adjusted to consider visibility of the upper edge of the sun. The user is then able to designate one or more observer locations by clicking on a figure of the terrain. For each location, the user is asked to input an observer height, in meters. For each location, the observer XYZ coordinates are then determined. The observer X and Y coordinates are simply the XY coordinates of where the user clicked. The Z coordinate is determined by adding the input height to the Z height of the terrain where the user clicked. Specifically, this height is found by looking at the nearest 5 (a variable input for “z_find”) terrain coordinates and using the max Z value. This is to ensure that a height of zero doesn’t put the observer below the terrain surface level.

From here, local horizon panoramas are generated for each designated observer location and compared with the path of the sun. Further detail about this process is given in the description for the “horizon_analysis” function below.


- [eph_azi,eph_elev] = **import_ephemeris**(filename) imports ephemeris azimuth and elevation data from .dat file.

        filename: combined path and filename of ephemeris .dat file
        eph_azi: ephemeris azimuth data, in degrees, wrapped from -180 to 180
        eph_elev: ephemeris elevation data, in degrees



- [z_c] = **z_find**(x_c,y_c,x,y,z,closest) returns the max z coordinate value for the set of n terrain coordinates in closest proximity to the input observer x and y coordinates (x_c, y_c)

        x,y: x and y coordinates of observer
        x,y,z: terrain coordinate data
        closest: number of terrain coordinates closest to the observer to consider. Max z value of these is returned.


- [phi,theta,dist] = **horizon_vals**(x_obs,y_obs,z_obs,x,y,z) computes azimuth and elevation of terrain data coordinates relative to observer locations.

        x,y,z_obs: observer x,y,z coordinates (use same reference frame as terrain data)
        x,y,z: terrain coordinate data
        phi: relative AZIMUTH value (in degrees from -180 to 180)
        theta: relative ELEVATION value (in degrees)
        dist: distance between observer and coordinate


- [phi_plot, theta_plot, dist_plot] = **horizon_clean**(phi, theta, viz) gets horizon line (azimuth, elevation) based on terrain relative azimuth/elevation data. The basic idea here is: Go from -180 to 180 azimuth, look at max n values in large arc. If small variance, find max value in small arc. If large variance, use max value in the large arc.

        phi: azimuth of terrain coordinate data relative to observer (in degrees)
        theta: elevation of terrain coordinate data relative to observer (in deg)
        viz: sets whether or not to visualize data (1 or 0)
        phi_plot: horizon line azimuth values
        theta_plot: horizon line elevation values
        dist_plot: horizon line distance values


- [ max_on, max_off ] = **max_on_off**( vector ) outputs max continuous sequence greater than zero and equal to zero in a given vector

        vector: input vector
        max_on: max number of non-zero values in a row in the vector
        max_off: max number of zero values in a row in the vector


- [LOS_set_percentage, LOS_set, sun_elev_rel, dist_sun_azi] = horizon_analysis(x_obs, y_obs, z_obs, x, y, z, eph_azi, eph_elev) performs illumination simulation analysis using the horizon method, in which an artificial horizon is created for the given terrain data and compared with the relative path of the sun.

    This is done by first computing, for each observer location, the local azimuth and elevation for every terrain coordinate. This raw azimuth (phi) and elevation (theta) data is then converted into a horizon line. This is effectively done by breaking the horizon into a series of segments and using the max elevation value in a segment. For robustness, this process actually first looks at a larger segment and assesses the standard deviation of values in the large arc. If this “forecast” arc has a lot of deviation, the max value in the large arc is reported as the horizon line. Otherwise, the max value of a smaller segment is used. The current angular sizes of the large and small arcs here are currently set as 5 degrees and 0.5 degrees. Figures illustrating the results of this process can be displayed.

    Once horizon lines for each location have been determined, they are compared with the loaded sun path contained in the selected ephemeris data. This is done by interpolating the horizon elevation for each azimuth value contained in the ephemeris data and comparing with the corresponding sun elevation data. Figures are then generated showing the sun path vs the horizon line, and the illumination percentages and max periods of continuous light or dark for each location are reported. These values are similarly also reported for the set of locations. This indicates the percentage of time-steps in which at least one location in the set can see the sun, as well as the max number of consecutive time-steps in which at least one location can see the sun, and the max number of consecutive time-steps in which no location can see it.

        x,y,z_obs: observer coordinates in XYZ coordinate frame (same as terrain coordinate data)
        x,y,z: terrain coordinate data
        eph_azi: sun azimuth from ephemeris data
        eph_elev: sun elevation from ephemeris data
        LOS_set_percentage: combined illumination percentage over ephemeris data points for set of observer locations
        LOS_set: illumination time histories for set of observer locations
        sun_elev_rel: sun elevation relative to horizon lines
        dist_sun_rel: distance from observer to horizon at sun positions




# Module 4: Location Search

This module first asks the user to select a directory of images—preferably images generated using module 2. The images in this directory are then imported, converted to black and white, and the resulting image data is stored in a 3D array. This image data array is saved as a mat file in the image directory since it’s a lot faster to load the mat file than to reimport all the image data. If this mat file exists in the directory, the module will load it rather than importing the raw images.

The user then has to specify a region of interest and give the max number of locations to include in each set. To specify the region of interest, the module creates an overall illumination figure for the loaded image data (stacking and normalizing all images), and the user clicks to designate two opposite corners of the search region. The search region is found by taking the max and min x and y coordinates of the two locations selected by the user. This search region is shown, and the option to either continue or re-select is given. Once the user selects to continue, they must enter the max number of locations to include in each set. This number represents the max number of locations that are considered in any given combination of locations. Finally, the user must specify the number of sets to evaluate. This input determines the number of sets of locations that will be evaluated using the set-cover algorithm.

The placement search starts by sorting the pixels in the designated search region by illumination percentage. The image frame coordinates of the n most frequently illuminated pixels are returned (where n is the input number of sets to evaluate). These points serve as the starting points in the set-cover algorithm. The set cover algorithm starts with a single point and then finds the pixel that is most frequently illuminated while the first is dark. This repeats for m-1 additional points, yielding a total of m points in the set (m is the input max number of locations to include in each set). The coordinates for these n sets of (at max) m locations are returned along with their corresponding illumination percentages. The image frame coordinates of each location set are stored in “sets”. The coordinates of the first set would be stored in sets{1}, for example. The illumination percentages returned show how the illumination percentage of each set increases with each additional point in the set. For example, if the user specified that 50 sets be evaluated of at max 5 locations each, the returned “percentages” array will be of size 5x50. The first column shows how the illumination percentage of set 1 changes with each additional point. The value percentages(1,1) gives the illumination percentage of location set{1}(1,:). The value percentages(1,2) gives the percentage of the time steps in which either location set{1}(2,:) or set{1}(1,:) is illuminated, and so on.

After completing the search, the set of locations with max illumination percentage are summarized, reported, and displayed.


- [ img_data ] = **load_img_data**( img_directory,threshold ) converts images in a given directory into black and white and stores the resulting data in a MATLAB struct, img_data. The black and white threshold value is set by "threshold".

    This function adds the path of the image directory, pulls the names of all the .png files in the directory, and determines the number of images that will be imported. Each image is then loaded and converted to black and while using the input threshold value. The resulting binary data is stored in a 3D array: (x pixel, y pixel, image number).

        img_directory: directory containing images
        threshold: threshold to use when converting to b&w (between 0 and 1)
        img_data: b&w imagery data


- [ x_max,y_max ] = **max_locs**( img_max_search,grid_x_range,grid_y_range,max_vals ) finds the array indices of the max values contained within a given range in a given array
 
    This function first finds the max values in each column within some specified range of indices in the input array. The max value of this vector is found. The indices of this max value are then found and stored. The max value found is set equal to the min value in the array. This process is repeated "max_vals" times.

        img_max_search: the array being searched
        grid_x_range: the x indices to include in the search
        grid_y_range: the y indices to include in the search
        max_vals: specifies the number of max value locations to return
        x/y_max: the array indices for the max values in the array


- [ set_store, percentage_store ] = **set_cover_search**( img_data_bw, x_max, y_max, max_locations, img_overall_illumination, grid_y_range, grid_x_range ) finds location combinations using a greedy set cover algorithm search method that maximize combined illumination percentage. This operates by starting with an initial point, then finding the point that is most illuminated while the first point is dark. Then the point that is most illuminated while points 1 and 2 are dark is found, and so on. The process stops if you hit 100% illumination (at least one location is illuminated at every time step), or if adding a new location doesn't improve the combined illumination of the set.

    This function loops through each starting pixel (described by x_max,y_max) and finds the percentage of time steps (as well as the indices) in which the intial point is illuminated. Based on this, time indices are found in which the point is dark. If no such indices exist, the set is saved, and the process continues to the next set. If dark indices are found for the initial point, a stacked and normalized image is created including just the images in which the points in the set are all dark. The max illuminated pixel in this image is returned and added to the set. The illumination percentage of the updated set is found and logged. This repeats until the specified max number of locations per set is reached, or until there are no dark indices found for the set. The sets found are stored in a cell array: sets{set number}(location number, [x value, y value]), and the percentages are stored in an array: percentages(number of locations, illumination percentage).

        img_data_bw: imagery daya
        x,y_max: x and y coordinates of initial starting points
        max_locations: max number of loctions to allow in each set
        img_overall_illumination: image to plot locations on for visualization
        grid_y,x_range: x and y values of search region
        set_store: sets of identified pixels
        percentage_store: illumination percentages for location combinations. Each column shows how the illumination percentage increases as the point in the corresponding row of set_store is added to the set.


- [ test_percentage,test_union ] = **illumination_union_test**( x_test,y_test,img_data_use ) gets overall illumination percentage and corresponding time history for set of image coordinates within given image data. The overall illumination percentage gives the percentage of images in which at least one set location is non-zero, and the time history gives the max value of the set locations in each image.

    This function first gets the number of locations included in the set being evaluated, as well as the number of images included in the given image data. For each image, the value of the first location is found and stored. This time history is then compared with that of each additional point. For each image, the max value given by one of the set locations is then stored. To get the illumination percentage of the set, this is converted to binary, summed, and normalized.

        x,y_test: x/y coordinates of pixel locations included in the set
        img_data_use: 3D array containing image data.


- **plot_locations**( img,y,x,grid_y,grid_x ) plots pixel locations and, optionally, search region in given image

    This function displays the input image, plots a rectange of the given grid coordinates if given, and draws markers at the given x and y image coordinates.

        img: image to be drawn on
        y,x: x,y coordiantes to plot
        grid_y,x: x and y image indices to draw box around






# Module 5: Height Analysis

The user first specifies a text file containing ephemeris data, downloaded from the JPL HORIZONS system. This data is extracted and imported into MATLAB. The user then needs to specify the corresponding XYZ terrain coordinate data. This is created in Module 1, and the input here expects a .mat file ending in “xyz”. The final user input is a directory containing synthetic images. As of version 0.5, Module 4 (placement search) saves the best set of locations found in a search region in that imagery directory as “best_set.mat”. Module 5 assumes that the set of locations being assessed are one such set of locations. A future version of this module will allow the user to specify locations using an alternative method. The location coordinates loaded from “best_set.mat” are in the image frame, so they are then converted into the XYZ frame. That is, the pixel coordinates of a location are converted into XY coordinates relative to the loaded XYZ terrain data.

The height analysis is a loop that increases location heights above ground level until the evaluated combination illumination percentage reaches 100%. As of version 0.5, the height increment is dynamic based and changes based on how low below the horizon the sun is, and how far away the horizon is at that azimuth. This is an attempt to cut down on computation time. Note that all location heights are raised together.


- [ xyz_x, xyz_y ] = **img2xyz**( pixel_x,pixel_y,x,y ) converts image frame pixel location to XYZ terrain coordinate frame

    This function operates using the assumption that the synthetic imagery (as of version 0.5) is always square (960 by 960 pixels) and sized to cover the max span of X or Y values in the terrain coordinate data. This lets us relate pixel unit length to the units of the XYZ terrain coordinate data.

        pixel_x,y: pixel coordinates in image frame. Origin is top left of image.
        x,y: terrain data coordinates (in XYZ frame).
        xyz_x,y: XYZ frame values of pixel coordinates





# Module 6: Projection Coverage Analysis

This module is intended to answer two questions. First, given a set of solar reflector locations and heights, where can sunlight be redirected? Second, is there a region into which sunlight can be continuously redirected? This module answers these questions by first generating line of sight (LOS) maps for every reflector position in the given set. Given some reflector diameter size, the influence of distance-based falloff is then computed for each of these LOS maps, and a combined power projection figure is generated. The corresponding “energy oasis” is then determined—this is the region that can benefit from redirected sunlight from all reflectors in the set.

The user is first asked to give terrain coordinate data (generated using Module 1) and an image directory (created in Module 2) to load a set of coordinates (created in module 4). The loaded image frame set location coordinates are converted to the terrain XYZ frame, and ground-level Z coordinates are found for each XY location using the terrain coordinate data. The user is then prompted to enter a reflector diameter value to use. This value affects the generated power projection figure by changing the distance-based drop-off. Finally, the user has to select the Blender scene originally used to generate the synthetic imagery.

Following this, the specified Blender scene is modified to generate LOS maps for each location in the set. Essentially, a point source light is placed at the XYZ position of each location in the set, and a bird’s eye view image is rendered and imported for each. The resulting LOS maps are converted to black and white and used to generate distance-based falloff maps using the given reflector diameter. Finally, the overlap of the distance-based falloff maps is computed to show what the “energy oasis” for the set of locations looks like.


- [ img ] = **blender_LOS_render**( scene_name, img_dir_name, x, y, z) renders a LOS map for a given location. This is done by modifying an existing input blender scene, rendering an image, saving it to a specified directory, and importing it.

    This function effectively acts as an interface between MATLAB and Blender. A DOS command is created that opens Blender in the background, opens the input Blender scene, runs a python script, and renders an image. Arguments are passed to the python function for communicating the position and height of the location being assessed, and the resulting image is imported into MATLAB.

        scene_name: path/name of Blender scene being modified (created using Module 2).
        img_dir_name: directory in which to temporarily save the generated LOS maps
        x, y, z: location (in XYZ frame) coordinates being assessed. Includes height.
        img: rendered LOS map image


- LOS_render_imagery.py – **LOS_render_imagery**(argv) modifies a Blender scene and renders a LOS map for a given location.

    This is a python script that is run within Blender. The script first reads the input arguments sent from the calling MATLAB function (blender_LOS_render). These arguments are the directory into which to save the rendered image and the XYZ coordinates of the location being assessed. A point light object is created and placed at this location, its energy is increased to ensure contrast in the rendered image, and ray-tracing shadows are enabled. The existing “Lamp” sun light source is turned off, a keyframe is created, and the scene is rendered using the existing camera object.

        argv[0]: directory into which to save rendered image
        argv[1-3]: location x, y, and z coordinates in terrain XYZ frame


- [ img ] = **LOS_falloff_map**( img_LOS, x_c, y_c, mirror_dia, x, y ) modifies a given LOS map to account for distance-based falloff using a given reflector diameter.

    This function works through every pixel in the given image and computes its distance from the given reflector location. Based on this distance, which is converted back into the same units as the terrain XYZ data, the apparent angular diameter of the mirror is computed and compared with the size of the solar disk. The fractional difference between the two (bound between 0 and 1) is used to scale the brightness of the given pixel. Note that the distance here doesn’t account for changes in elevation. This can be done, but testing showed that it would increase the computation time by several orders of magnitude.

        img_LOS: LOS image being modified
        x,y_c: image-frame pixel coordinates of reflector location
        mirror_dia: diameter of reflector (in meters)
        x, y: XY terrain coordinate data
        img: output modified LOS map including distance-based falloff




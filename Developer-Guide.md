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

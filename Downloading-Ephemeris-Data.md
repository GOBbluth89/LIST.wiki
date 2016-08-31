Ephemeris data is obtained using the JPL HORIZONS system: http://ssd.jpl.nasa.gov/horizons.cgi#top  

1. Change “Ephemeris Type” to “Observer Table” and click “Use Selection Above”  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/eph_set_type.png)

2. Change “Target Body” to (under list of Suns and Planets) “Sun” and click “Select Indicated Body”  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/eph_set_target.png)  

3. Change “Observer Location” to the reported center Latitude and Longitude for the model, set “Altitude” to 0, and set “Body ID” to 301 (the Moon) before selecting “Use Specified Coordinates. NOTE: Negative longitude is WEST, and Negative latitude is SOUTH.  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/eph_set_observer.png)  

4. Change “Time Span” to your desired time span and step size. There will be one synthetic image rendered for each time step. Select “Use Specified Times”.  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/eph_set_time.png)  

5. Change “Table Settings” to the following settings. Include only “Apparaent AZ & EL”, and ensure “CSV format” is checked.  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/eph_set_data.png)  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/eph_set_format.png)  

6. Change “Display/Output” to “download/save”. This will download a text file containing the desired ephemeris data.  
![](https://github.com/GOBbluth89/LIST/blob/master/user_guide_files/eph_set_output.png)

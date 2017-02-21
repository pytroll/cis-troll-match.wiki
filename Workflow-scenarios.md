Below is the description of the basic scenario that could be used for the demonstration at the EUMETSAT 2017 conference in Rome.

# GEO, LEO and Lidar observations matchup

* Read in observations with different type of geometry: polar orbiter, geostationary and lidar 1d measurements.
* Perform parallax correction
* The reading is done with satpy and passed to cis for collocation
* Perform strict intersecting match (use locations where observations from all three sets are present)
* Result is a pandas.dataframe object that contains matchups with all observations. Dataframe object has plotting and statistical methods already implemented.

# TODO:
* Select the test date for the demonstration
* Identify the products (Cloud Mask, CTH, CPH, lidar products listed below)

#Notes:
comment by @ankesmhi
##
-for matching cloud Mask to Lidar features SMHI should contribute the rules. there is no one to one match to a single lidar feature! at what stage should this be done?
##
-quality flags should be observed - guess this step is prior to parallax correction

# Notes
## Reading CALIOP data
comment by @ninahakansson on which channels should be used:
```
These ones we are currently not matching as they are larger and we have not needed them yet:
        "Spacecraft_Position"
        "Attenuated_Backscatter_Statistics_1064" 
        "Attenuated_Backscatter_Statistics_532"
        "Attenuated_Total_Color_Ratio_Statistics" 
        "Volume_Depolarization_Ratio_Statistics" 
        "Particulate_Depolarization_Ratio_Statistics" 
        "Cirrus_Shape_Parameter" 
        "Cirrus_Shape_Parameter_Invalid_Points"
        "Cirrus_Shape_Parameter_Uncertainty" 

These we are using much:
         'elevation'
           'longitude'
            'latitude'
            'layer_top_altitude'
            'layer_top_temperature'
            'layer_top_pressure'
            'midlayer_temperature'
            'layer_base_altitude'
            'number_layers_found'
            'igbp_surface_type'
            'nsidc_surface_type'
            'profile_time'
            'feature_classification_flags'
            'day_night_flag'
            'feature_optical_depth_532'
            'single_shot_cloud_cleared_fraction'
            'profile_id'

And from the version 4 I would want also this one:
ssNumber_Layers_Found (3 or 15 pixel in this correspond to one pixel in NumberLayers_Found (1km or 5km))

For a match pixel in 1km calipso file, I would want to know how many of the 3 pixels in ssNumber_Layers_Found where greater than 0.
```
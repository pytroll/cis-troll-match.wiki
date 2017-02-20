## Scenario 1: GEO, LEO and Lidar observations matchup

* Read and collocate observations with different type of geometry: polar orbiter, geostationary and lidar 1d measurements.
* Perform parallax correction
* The reading is done with satpy and passed to cis for collocation
* Perform strict intersecting match (use locations where observations from all three sets are present)
* Result is a pandas.dataframe object that contains matchups with all observations. Dataframe object has plotting and statistical methods already implemented.
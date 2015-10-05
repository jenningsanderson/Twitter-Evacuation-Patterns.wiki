#Re-Clustering the Users

I am re-clustering the users for better estimates. the new parameters are:

    dbscanner = EpicGeo::Clustering::DBScan.new(tweets, epsilon=100, min_pts=5)

Clusters will have a diameter of 100 meters with a minimum of 5 points. Over such a short distance, I don't think the projection should matter very much.  Furthermore, I am making a copy of the original database called ```sandygeo_oct4_backup```.

I will run this script in parallel and flag users with status 40 for each success.
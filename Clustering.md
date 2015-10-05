#Clustering the Users

Currently, I am re-clustering the users for better estimates. the new parameters are:

    dbscanner = EpicGeo::Clustering::DBScan.new(tweets, epsilon=100, min_pts=5)
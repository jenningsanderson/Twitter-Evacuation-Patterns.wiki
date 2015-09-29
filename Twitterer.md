#The Twitterer Class
The Twitterer class starts like this:

    include Mongoid::Document
    embeds_many :tweets

These are the basic user fields: 

    field :id_str,                             type: String
    field :handle,                             type: String
    field :account_created,                    type: Time
    field :tweet_count,                        type: Integer, default: -1


    # field :issue,                            type: Integer #A flag for keeping track of processing -- in Mongo
    field :flag,                               type: Integer, default: -1

Cluster Information:

    field :cluster_locations,                  type: Hash, default: {}
    field :unclustered_percentage,             type: Integer, default: -1

Currently Deprecated:

    field :unclassifiable,                     type: Boolean, default: false
    field :rel_movement,                       type: Array

Evacuation Information: 

    field :evacuated,                          type: String, default: nil
    field :secondary,                          type: String, default: nil



Next is an array of cluster keys sorted by their t-scores (t-scores need to be normalized) for the two weeks before landfall. We can use this entry to define a base cluster for a user.

    field :two_week_prior_clusters,            type: Array


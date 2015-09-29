#The Twitterer Class
The Twitterer class starts like this:

    include Mongoid::Document
    embeds_many :tweets

These are the basic user fields: 

    field :id_str,                             type: String
    field :handle,                             type: String
    field :account_created,                    type: Time

    # field :issue,                            type: Integer #A flag for keeping track of processing -- in Mongo
    field :flag,                               type: Integer, default: -1

    field :cluster_locations,                  type: Hash, default: {}
    field :unclustered_percentage,             type: Integer, default: -1

    field :unclassifiable,                     type: Boolean, default: false
    field :rel_movement,                       type: Array

    field :evacuated,                          type: String, default: nil
    field :secondary,                          type: String, default: nil

    field :tweet_count,                        type: Integer, default: -1

    field :two_week_prior_clusters,            type: Array

This is an array of cluster keys sorted by their t-scores (t-scores need to be normalized) for the two weeks before landfall. We can use this entry to define a base cluster for a user.
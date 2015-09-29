#The Twitterer Class
The Twitterer class starts like this:


    include Mongoid::Document
    embeds_many :tweets
	
    #Define User fields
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
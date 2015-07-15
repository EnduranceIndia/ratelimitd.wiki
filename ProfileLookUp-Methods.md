# ProfileLookup Methods Wiki                                                                                                                          

* #### ProfileLookupMethod = 'None'
    * This Lookup type returns the profile for any key as 'default'

    * You can use this to have the same 'profile' for all keys and apply the same rate limits for everyone


* #### ProfileLookupMethod = 'HTTP/HTTPS'

    * This Lookup type performs a http/https get request to the url mentioned and expects the only the profile of the key returned.

    * Any '%s' is replaced with the key under the profile before making the call.

    * The profile of the key is cached in redis as determined by the ProfileCacheTime in secs.[Set to '0'(zero) to disable the cache]
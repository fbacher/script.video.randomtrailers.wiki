# Resource Usage
Each time back-end is started:
* (if configured) All movies in local database are filtered and a minimal amount of information is kept in memory
* (if configured) The ids and titles of any previously discovered TMDb movies matching the search criteria are loaded in memory
* (if configured) The ids and titles of any previously discovered TFH movies are loaded in memory
* If any additional TMDb trailers are needed (based on settings), a background thread begins searching for them and adding them to the cache (per settings).
* Similarly, if any additional TFH trailers are needed (based on settings), a background thread downloads and caches them (per settings).
* Several background threads perform any additional required discovery, filtering and audio normalization on a demand basis
* Remote queries are throttled down initially to favor local database
* Remote queries are throttled down after a reasonable number have been discovered
* If audio Normalization is selected, then ffmpeg is used to normalize before playing. Results can be cached. 
* Cache garbage collection can be configured multiple ways. Typically runs 4 hours after startup and in the middle of each night
* Each trailer source (local, TMDb, iTunes, TFH) runs in a separate thread, in parallel. More processing may be required after initial discovery. Randomness is gained by reshuffling movies as they are discovered.
* Each trailer source has another thread to discover any additional information or other processing required to play. For each thread, ready to play trailers are placed in a three-element queue in order to limit resource usage and provide a decent buffer.
* Another thread waits for a request to get a trailer to play and serves one prepared by the other threads
* Full movie information loaded just before a trailer is played and kept for a minimal amount of time. (If enabled) caching reduces the impact.

As movies are played, detailed information is downloaded as necessary along with trailers and images

## Created Files
* Cached files 
* There are 10 smart-playlists that the user can save the movie for the currently running trailer by pressing a numeric key (0-9). They are stored in userdata/playlists/video
## Deleted Files
* See cache garbage collection

# Cache
* If configured, downloaded trailers and movie information is cached in order to reduce network load to providers, which can be substantial in the aggregate and may cause throttling by providers
* The cache garbage collector will delete cached files, depending upon configuration.
* If the cache is not configured, then files are still downloaded and and persisted for a short time, perhaps a day
* Note that the backend service creates,deletes and deletes cached files, they are by default stored in userdata/addon_data/script.video.randomtrailers/cache

# Kodi Database
By default, as TMDb ids are discovered for library movies, the movie entries are updated to include the TMDb ID. This reduces remote queries to TMDb to rediscover.


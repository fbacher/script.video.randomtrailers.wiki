# Resource Usage
Each time back-end is started:
* (if configured) All movies in local database are filtered and the MovieInfo is loaded in memory
* (if configured) TMDB, iTunes and TFH are queried for movie titles with trailers. Caching reduces remote queries
* TMDB may be configured to search for a large number of movie titles
* Remote queries are throttled down initially to favour local database
* Remote queries are throttled down after a reasonable number have been discovered
* If audio Normalization is selected, then ffmpeg is used to normalize before playing. Results can be cached. 
* Cache garbage collection can be configured multiple ways. Typically runs ~10 minutes after startup and in the middle of each night
* Each trailer source (local, TMDB, iTunes, TFH) runs in a separate thread, in parallel. More processing may be required after initial discovery. Randomness is gained by reshuffling movies as they are discovered.
* Each trailer source has another thread to discover any additional information or other processing required to play. For each thread, ready to play trailers are placed in a three-element queue in order to limit resource usage and provide a decent buffer.
* Another thread waits for a request to get a trailer to play and serves one prepared by the other threads
* Discovered movie information is kept in memory so that subsequent plays will not require extra processing

As movies are played, detailed information is downloaded as necessary along with trailers and images

## Created Files
* Cached files 
* "playlist" files (experimental). Written by both script.service.randomtrailers.backend and script.video.randomtrailers, they are stored in script.video.randomtrailers userdata.
## Deleted Files
* See cache garbage collection

# Cache
* If configured, downloaded trailers and movie information is cached in order to reduce network load to providers, which can be substantial in the aggregate and may cause throttling by providers
* The cache garbage collector will delete cached files, depending upon configuration.
* If the cache is not configured, then files are still downloaded and and persisted for a short time, perhaps a day
* Note that the backend service creates,deletes and deletes cached files, they are by default stored in userdata/addon_data/script.video.randomtrailers/cache

# Kodi Database
By default, as TMDB ids are discovered for library movies, the movie entries are updated to include the TMDB ID. This reduces remote queries to TMDB to rediscover.


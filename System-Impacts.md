# Resource Usage
Each time back-end is started:
* (if configured) All movies in local database are filtered and the MovieInfo is loaded in memory
* (if configured) TMDB & iTunes are queried for movie titles
* TMDB may be configured to search for a large number of movie titles 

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
* Note that script.service.randomtrailers.backend creates,deletes and deletes these files, they are by default stored in script.video.randomtrailers userdata

# Kodi Database
By default, as TMDB ids are discovered for library movies, the movie entries are updated to include the TMDB ID. This reduces remote queries to TMDB to rediscover.

# Coupling between script.video.randomtrailers and script.service.randomtrailers

Welcome to the Kodi-script.video.randomtrailers wiki!

Mission: To resurrect the orphaned and non-functioning Kodi random trailers screensaver and script.

## Status:
A near complete rewrite. A lot more function, but a lot bigger. Alpha. Fully functional, but limited testing with Kodi 19 using the Python shipped with Kodi (3.8).

## Major accomplishments:
* Feature complete
* Multi-threaded to speed up discovery, improve randomness and eliminate wait to download information before each play of remote content


## Among the features:
* Gets trailers from the library, TMDB, Apple, TFH and local trailers folder
* Falls back to TMDB for missing trailers from local database
* Falls back to TMDB for missing local and TFH movie details
* Can determine TMDB_ID from local database, from IMDB_ID in database, from title/date lookup or guess from title/runtime or just title
* Supports a local cache for trailers and information downloaded from remote sites
* Supports Normalization of audio, mostly to help ghastly trailers/clips originating from youtube
* Genre, Certification, year and other filtering capabilities for local, TMDB and TFH
* Can configure various cache attributes: max size, max number of files, max % of disk, delete old files.
* Plugin runs stand alone or as a screensaver
* Back-end is a separate long-running service, reducing startup time and high startup cost
* User ability to add current trailer to a playlist mostly to flag movies that they would like to watch, or note for any reason
* Internationalized (limited testing). All messages use translation system. Country code and language used in remote movie queries
* Genre information is loaded from .xml files allowing customization 
* Certification/Rating information is loaded from .xml files to allow different rules and names by country. (Kodi appears to have some limitations in this area: ratings do not include country info.)
* Some statistics
* Reports of movies without trailers, actor and  genre lists
* Support for Text to Speech plugin (under development)

## Roadmap:
### First Release:
* Some tests written and running (load up Japanese movies from the different supported sources and verify no issues)
* One addon, with three extension points:
    1. A trailer discovery module that performs the hard work of finding and caching the trailers. Runs the life of a Kodi session.
    1. A Frontend is the user facing app. It is used for both screensaver and manual launch. 
    1. A screensaver service. This thin piece of code gets launched by Kodi's screensaver function. It then starts up the frontend.

### Future Plans:
* Investigate feasibility of iTunes trailer support (mostly a licensing issue)
* Add support for other trailer sites
* Consider more filtering abilities to trailers:
    1. Add ability to temporarily altering filter without purging previously discovered metadata
    1. Watched, unWatched, or don't care  
    1. Based on frequency of tags/genres/years in library that are: watched, unwatched, don't care.   
    1. Based on the top n actors in movies from the library that are watched, unwatched, don't care.   
    1. Investigate if a common code filter exists in Kodi to make filtering more powerful.  
    1. Save and select filters  
    1. Define API to for Trailer discovery module for other apps, including remote apps enjoyment.
    1. More tests
    1. Restore support for RottonTomatoes
    1. The ability to have trailers play in some theme:
        a. Movies similar to recently played movies (actor/genre/age)
        a. Play trailers in clusters of similar movies (genres, actors, etc.)
        a. This require lots of experimentation
    1. Select trailers from a playlist


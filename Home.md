Welcome to the Kodi-script.video.randomtrailers wiki!

Mission: To resurrect the orphaned and non-functioning Kodi random trailers screensaver and script.

## Status:
Very pre-alpha. Have functioning reasonably well running with Kodi 18 using Python 2.7 with _future_ compatibility with Python 3.7. 

## Major accomplishments:
* Functioning
* Much refactoring, much more to be done
* Made multi-threaded to speed up discovery, improve randomness and eliminate wait to download information before each play of remote content
* Bullet-proofing to handle exceptions and shutdown properly
* Adding debug/trace enhancements
* Bringing up to current Kodi standards

## Roadmap:
### First Release:
* Complete refactoring, stabilization and bringing up to Kodi Standards
* English only, but with source language neutral
* Able to handle non-English input (movie titles, description, etc.). 
* Tests written and running (load up Japanese movies from the different supported sources and verify no issues)
* Split into 3 addons:
    1. Trailer discovery module that will perform the hard work of finding and caching the trailers  
    1. script.video.randomtrailers that will provide a Program that end-users can manually run. Will likely have additional features over the screensaver 
    1. screeensaver addon that can be configured to run when idle.  

### Future Plans:
* Fully support all languages  
* Add more filtering abilities to trailers:   
    1.  Date ranges, tags  
    1.  Watched, unWatched, or don't care  
    1.  Based on frequency of tags/genres/years in library that are: watched, unwatched, don't care.   
    1.  Based on the top n actors in movies from the library that are watched, unwatched, don't care.   
    1. Ability to apply the new filters to remote sources (i.e. search TMDB for movies meeting filter criteria and play random selection)  
    1. Improve randomness of trailers from TMDB and iTunes: (popular, upcomming, etc.)  
    1. Investigate if a common code filter exists in Kodi to make filtering more powerful.  
    1. Save and select filters  
* Ability to tag trailers (perhaps use numeric keys to store playing movie information into playlists)
* Ability to create reports (assuming Kodi allows this) showing whether a movie has a trailer, if it is local or remote and if it somehow looks odd
* See if there is a way to use Dynamic Range Compression on audio in order to moderate the large swings in audio found in trailers.
* Define API to for Trailer discovery module for other apps, including remote apps enjoyment.
* More tests
* Bring up to full Python 3.7, whenever Kodi has migrated.


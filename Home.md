Welcome to the Kodi-script.video.randomtrailers wiki!

Mission: To resurrect the orphaned and non-functioning Kodi random trailers screensaver and script.

## Status:
Largely rewritten. Very pre-alpha. Have functioning reasonably well running with Kodi 18 using Python 2.7 with _future_ compatibility with Python 3.7. 

## Major accomplishments:
* Functioning
* Much refactoring, more to be done, but can see light at end of tunnel
* Made multi-threaded to speed up discovery, improve randomness and eliminate wait to download information before each play of remote content
* Bullet-proofing to handle exceptions and shutdown properly
* Adding debug/trace enhancements
* Bringing up to current Kodi standards


## Among the features:
* Designed to be Python 2/3 friendly, but I have yet to test in a Python 3 environment
* Gets trailers from the library, TMDB,Apple and local trailers folder.
* Falls back to TMDB for missing trailers from local database
* Falls back to TMDB for missing movie details from Apple
* Supports a local cache for trailers and information downloaded from TMDB
* Supports Normalization of audio, mostly to help ghastly recordings originating from youtube
* Adds much more Genre filtering capabilities for local, TMDB and Apple
* Adds year range and other filtering
* Has maximum time limit for trailer, to address very long clips or full movies masquerading as trailers
* Runs as a screensaver as well as a plugin
* Back-end is a separate long-running service, reducing startup time and high startup cost

##Other features, which I am experimenting with, but which may not make the final product include:
* User ability to add current trailer to a  "playlist" mostly to flag movies that they would like to watch, or note for any reason
* Some statistics
* Reports of movies without trailers, actor and  genre lists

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
    1.  Watched, unWatched, or don't care  
    1.  Based on frequency of tags/genres/years in library that are: watched, unwatched, don't care.   
    1.  Based on the top n actors in movies from the library that are watched, unwatched, don't care.   
    1. Investigate if a common code filter exists in Kodi to make filtering more powerful.  
    1. Save and select filters  
* Define API to for Trailer discovery module for other apps, including remote apps enjoyment.
* More tests
* Bring up to full Python 3.7, whenever Kodi has migrated.
    1. Restore support for RottonTomatoes
    1. Add support for other trailer sites
    1. The ability to have trailers play in some theme:
        a. Movies similar to recently played movies (actor/genre/age)
        a. Play trailers in clusters of similar movies (genres, actors, etc.)
        a. This require lots of experimentation
    1. Select trailers from a playlist


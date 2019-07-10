## Cache
* Disabling cache does not clear it
* Changing cache location does not clear old location
* Images not cached
* Need cache index
## onAction
* Actions/keys not defined in xbmcgui/Window Action Ids are crudely handled. They are either ignored or cause plugin exit. At least some can not be intercepted.
## Testing
* No tests
## Playlists
* Generated playlists are crude
* Need to define format/capabilities
## Help
* Need quick help
## Bugs
* Code that decides that user requested to play a movie via JSON/RPC does not work for remote (ex. youtube) videos. This is due to Youtube not passing movie metadata (fake genre info) through to final playing video
## Genre
* English/US centric.
* Need ability to import definition of genres
* Allow user modification of genres
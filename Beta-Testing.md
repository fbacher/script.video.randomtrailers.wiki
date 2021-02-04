# Overview
I have been running this plugin on a daily basis for several years of development. Normally it is run with settings:
* Play local, TMDb and TFH trailers
* Filter on date range, Genres and Certifications
* Max trailers to download on the order of 1,000 for each site
* Cache with very long expiration time-limit, no size limit
* Use my own TMDb API key (strongly suggest getting your own, otherwise the bandwidth is shared with all of it's users, see below)
* Dependency on Youtube-dl may also need its own API keys

Depending upon the settings, a lot of metadata and trailers may be downloaded. This can make the plugin sluggish at first and even repeat trailers until a sufficient number have been downloaded. 

My test machine has lots of disk, 3.6GHz cpu and 32G RAM. I am very eager to hear from other's experiences. There are likely a number of changes that can be made to improve performance on less-powered machines. In order to work on this I need details and the settings.xml.

Related to the above, I need to know any complaints about the plugin being too-big, overweight or complicated. 

Reporting Bugs:
* Enable Kodi debugging
* Using RandomTrailers settings, enable debug logging and extra-verbose logging
* Rerun and send complete kodi.log, addons/script.video.randomtrailers/settings.xml and a description of the problem

How to get TMDb API key
* Create an account on themoviedb.org
> * Select **More** tab, choose API
> * Select Account
> * Follow instructions to create Account
* Login, select the button at top-right of page with your initials. Select Settings
* Under Settings (on left side of page) select API
* Individuals can get an API key for their use with applications
* Once you get the key, enter the **API Key (v3 auth)** value into RandomTrailers settings, Advanced Tab

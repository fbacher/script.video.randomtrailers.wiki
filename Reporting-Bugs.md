REPORTING BUGS
See https://kodi.wiki/view/HOW-TO:Submit_a_bug_report

Enable kodi debugging. You can either do this through kodi settings (see Kodi web
pages for this). Or create <kodi_isntall_dir>/userdata/advancedsettings.xml with
the following:

<advancedsettings>
    <loglevel>1</loglevel>
    <debug>
         <extralogging>false</extralogging>
    </debug>
</advancedsettings>

Next, configure Random Trailers plugin settings. Select "Experimental" tab,
then select "Enable Debug", Choose "Logging Level" of "EXTRA VERBOSE DEBUG",
also enable other radio buttons.

Restart Kodi, reproduce problem.
Paste the entire kodi.log,
 <kodi_install_dir>/userdata/addon_data/script.video.randomtrailers/settings.xml
 and a description of the problem to: https://paste.kodi.tv/.
 Report the problem and the id returned by paste.kodi.tv on the Kodi forum for
 randomtrailers:
 https://forum.kodi.tv/showthread.php?tid=346536&highlight=randomtrailers
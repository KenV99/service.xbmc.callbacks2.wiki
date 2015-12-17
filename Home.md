## Summary:
This addon for XBMC provides users to configure commands to be executed for some common events in XBMC.

Four different script types are available:
1. OS dependent scripts including support for custom arguments and shell.
2. Python scripts that are executed within the XBMC namespace with custom arguments.
3. Execution of XBMC builtins (see the XBMC wiki).
4. Execution of HTTP requests (actually other url types are supported). No custom arguments here.

The addon can execute on the following events:
 1. Startup
 2. Idle Time
 3. Shutdown
 4. Screensaver starts/ends
 5. Library database scan starts/ends
 6. User profile changed
 7. Stereoscopic mode changed
 8. Playback started
 9. Playback paused
10. Playback resumed
11. Playback stopped
12. Playback seek chapter
13. Queue next item
14. Database clean starts/ends
15. DPMS activated/deactivated
16. Simple string matching in kodi.log
17. Regex string matching in kodi.log
18. Kodi window with specific id opens or closes

At the time of execution, the following arguments can be passed to the regular and python scripts:
1. The event starting the script
2. The media type playing (music, movie, television, liveTV, other)
3. The filename playing
4. The video or music title
5. The video aspect ratio
6. The video resolution
7. The stereoscopic mode
8. The path for the current profile

For the log matching functions, the line of the log that matches can be optionally be passed.
For the window matching functions, the window id can be passed.

Scripts can be tested from the settings page. Users can configure the polling interval. There is feedback regarding errors and messages returned from command execution.
It also provides the ability to pickup external player starts and stops (currently a bug in 13.0-13.1).
The profile change, stereoscopic mode change and external player monitor run in separate threads to minimize the impact on the processor.
A sample python file is provided (testme.py) that can be selected from the settings page and can be used for testing what the runtime arguments look like for specific events.

The log monitor and window monitors are only started if there are tasks to be performed in order to prevent additional processing overhead. Lower power systems such as the Rpi may suffer performance issues with either or both of these enabled. Every effort has been made to optimize these routines to reduce overhead while providing acceptable performance. That being said, there may be a lag of up to one second between a log event or window event and launching the task associated with it. Furthermore, the simple string matching requires less processing power than the regex matching.

For the log events, both a match and nomatch string can be provided. If both are present, the task fires only if:
"_match AND NOT nomatch_".

For the window events, the proper window id's can be found here: [http://kodi.wiki/view/Window_IDs](http://kodi.wiki/view/Window_IDs)

Currently the script file needs to be manually installed into your addon directory.

**FAQ**
Can I fire an event when _such and such_ occurs?

Basically _every_ event available via the python API along with custom log monitors and window monitors have been included. So in most every case the answer is NO.

My script/program/http isn't working, can you help?

Make sure you first use the included test routines from the settings screen. For linux based systems, a frequent issue is that the execute bit has not been properly set for the file/directory for the user under which kodi is running.
If you can't get it to work and you post in the forum, make sure that you upload a kodi.log file to pastebin or similar and include the link in your post. Little to no help can be provided without a log.




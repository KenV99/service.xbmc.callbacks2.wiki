## Summary:
This addon for XBMC provides users to configure commands to be executed for some common events in XBMC.

Four different script types are available:

1. OS dependent scripts including support for custom arguments and shell.

2. Python scripts that are executed within the Kodi namespace with custom arguments.

3. Execution of Kodi builtins (see the Kodi wiki).

4. Execution of HTTP requests (actually other url types are supported). No custom arguments here.


The addon can execute on the following events:
* Startup
* Idle Time
* Shutdown
* Screensaver starts/ends
* Library database scan starts/ends
* User profile changed
* Stereoscopic mode changed
* Playback started
* Playback paused
* Playback resumed
* Playback stopped
* Playback seek chapter
* Queue next item
* Database clean starts/ends
* DPMS activated/deactivated
* Simple string matching in kodi.log
* Regex string matching in kodi.log
* Kodi window with specific id opens or closes

At the time of execution, the following arguments can be passed to the regular and python scripts:
* The event starting the script
* The media type playing (music, movie, television, liveTV, other)
* The filename playing
* The video or music title
* The video aspect ratio
* The video resolution
* The stereoscopic mode
* The path for the current profile

For the log matching functions, the line of the log that matches can be optionally be passed. Note that the regex match ignores case. Both functions search the log line by line so multiline match conditions cannot be used.

For the window matching functions, the window id can be passed.

Scripts can be tested from the settings page. Users can configure the polling interval. There is feedback regarding errors and messages returned from command execution.
It also provides the ability to pickup external player starts and stops (currently a bug in 13.0-13.1).
The profile change, stereoscopic mode change and external player monitor run in separate threads to minimize the impact on the processor.
A sample python file is provided (testme.py) that can be selected from the settings page and can be used for testing what the runtime arguments look like for specific events.

The log monitor and window monitors are only started if there are tasks to be performed in order to prevent additional processing overhead. Lower power systems such as the Rpi may suffer performance issues with either or both of these enabled. Every effort has been made to optimize these routines to reduce overhead while providing acceptable performance. That being said, there may be a lag of up to one second between a log event or window event and launching the task associated with it. Furthermore, the simple string matching requires less processing power than the regex matching.

For the log events, both a match and nomatch string can be provided. If both are present, the task fires only if:
_match AND NOT nomatch_.

If you are using the log regex match, I suggest taking a complete log and pasting it into the page at [http://pythex.org/](http://pythex.org/) and then create your regex to see that it matches what you intend. Again, the search is done on individual lines, so multiline matches are not possible.

For the window events, the proper window id's can be found here: [http://kodi.wiki/view/Window_IDs](http://kodi.wiki/view/Window_IDs)

Currently the script file needs to be manually installed into your addon directory.

**FAQ**

Can I fire an event when _such and such_ occurs?

Basically _every_ event available via the python API along with custom log monitors and window monitors have been included. So in most every case the answer is NO.

My script/program/http isn't working, can you help?

Make sure you first use the included test routines from the settings screen. For linux based systems, a frequent issue is that the execute bit has not been properly set for the file/directory for the user under which kodi is running.
If you can't get it to work and you post in the forum, make sure that you upload a kodi.log file to pastebin or similar and include the link in your post. Little to no help can be provided without a log.




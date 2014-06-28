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
 5. Library database updated
 6. User profile changed
 7. Stereoscopic mode changed
 8. Playback started
 9. Playback paused
10. Playback resumed
11. Playback stopped

At the time of execution, the following arguments can be passed to the regular and python scripts:
1. The event starting the script
2. The media type playing (music, movie, television, liveTV, other)
3. The filename playing
4. The video or music title
5. The video aspect ratio
6. The video resolution
7. The stereoscopic mode
8. The path for the current profile

Scripts can be tested from the settings page. Users can configure the polling interval. There is feedback regarding errors and messages returned from command execution.
It also provides the ability to pickup external player starts and stops (currently a bug in 13.0-13.1).
The profile change, stereoscopic mode change and external player monitor run in separate threads to minimize the impact on the processor.
A sample python file is provided (testme.py) that can be selected from the settings page and can be used for testing what the runtime arguments look like for specific events.

Currently the script file needs to be manually installed into your addon directory.



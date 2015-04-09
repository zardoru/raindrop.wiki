By default, raindrop uses WASAPI exclusive mode audio, which means all other applications (by default) get blocked. 

Enabling shared mode is a bit more involved, but usually aids with keeping a lower latency setup while not blocking all other applications from having sound.

First of all, go to the Audio section of your config.ini and set these: 
>UseWasapi = 1   
>WasapiDontUseExclusiveMode = 1

You are not done yet. On the lower right corner of the desktop there's a speaker icon. Right-click it then select "Playback Devices". Right-Click the currently enabled device then go to the Advanced tab, and from the list in "Default format" pick 24 bit, 44100Hz.

Accept and close that window, then open raindrop. Ta-da!
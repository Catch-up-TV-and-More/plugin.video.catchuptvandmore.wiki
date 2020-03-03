If you have any issue or if you want to report a bug, please open an issue on GitHub or post a message on the forum thread.

## Activate more logs

This procedure enable debugs logs of the `inputstream.adaptive` `curl` part:

```xml
<advancedsettings>
   <loglevel hide="true">3</loglevel>
   <setting id="debug.extralogging">true</setting>
   <setting id="debug.setextraloglevel">64</setting>
</advancedsettings>
```
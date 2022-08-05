The simplest way to use this library is through the static **[NGIO](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NGIO)** class.  This class acts as a wrapper for all the major features of [Newgrounds.io](https://www.newgrounds.io).

# Initializing

You will need to initialize the NGIO class before making any calls to the server.
```c#
// Set up the options for NGIO
var options = new Dictionary<string,object>() 
{
    { "version",            "1.0.0" },
    { "checkHostLicense",   true },
    { "autoLogNewView",     true },
    { "preloadMedals",      true },
    { "preloadScoreBoards", true },
    { "preloadSaveSlots",   true }
};

// initialize the API, using the App ID and AES key from your Newgrounds project
NGIO.Init(AppID, AesKey, options);
```
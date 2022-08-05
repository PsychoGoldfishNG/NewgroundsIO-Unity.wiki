The simplest way to use this library is through the static **[NGIO](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NGIO)** class.  This class acts as a wrapper for all the major features of [Newgrounds.io](https://www.newgrounds.io).

# Initializing

You will need to initialize the **NGIO** class before making any calls to the server.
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

# User sessions
Any feature that loads or posts to a user account will require a valid user session.  
If your game is hosted on Newgrounds, a session ID is always passed to your game via the hosted URI.  
In all other cases you will have to pull a session ID from the Newgrounds.io API, and save them if you the user wants you to remember their login.

The **NGIO** class has built-in methods for acquiring and verifying session ids, but you will need to check the status of any sessions to know what to do with them.

The simplest way is to use the **GetConnectionStatus** coroutine, like so:

```c#
// Runs once per frame
void Update()
{
    /** 
     * Even though we call this on every frame, it will only trigger OnConnectionStatusChanged
     * when there is an actual status change
     **/
    StartCoroutine(NGIO.GetConnectionStatus(OnConnectionStatusChanged));
}

public void OnConnectionStatusChanged(string status) {

    // You blocked the website hosting this game!
    if (!NGIO.legalHost) {

        /**
         * Do something here to inform the player where they can play the game legally.
         * You can have a button that calls NGIO.LoadOfficialUrl(); when clicked.
         */
         return;
    }

    if (NGIO.isDeprecated) {

        /**
         * This is a good place to show a 'New version available' message.
         * Throw in a button that calls NGIO.LoadOfficialUrl(); when clicked.
         */
    }

    // If the user is currently logging in, this will be true.
    if (NGIO.loginPageOpen) {

        /**
         * Here you should present the user with a 'please wait' message.
         * You should also show a 'Cancel Login' button, so they aren't
         * stuck on this message if they close their login browser 
         * without actually logging in.
         *
         * Your cancel button should call NGIO.CancelLogin();
         */

    // Here is where we check the actual status of the session.
    } else {
    
        switch(status) {

            case NGIO.STATUS_CHECKING_LOCAL_VERSION:
                /**
                 * We're loading the host license and latest version info.
                 * Show a 'please wait' message.
                 */
                break;

            case NGIO.STATUS_PRELOADING_ITEMS:
                /**
                 * We're preloading medals, scoreboards, save slots, etc...
                 * Show a 'please wait' message.
                 */
                break;

            case NGIO.STATUS_LOGIN_REQUIRED:
                /**
                 * We have a valid session ID, but the player isn't logged in.
                 * Show a 'Log In' button, and a message about how the player
                 * needs to sign in to use certain features.
                 *
                 * The 'Log In' button should call NGIO.OpenLoginPage();
                 *
                 * It is also good practice to provide a 'No Thanks' button
                 * for players who don't want to sign in.
                 *
                 * The 'No Thanks' button should call NGIO.SkipLogin();
                 */
                break;

            case NGIO.STATUS_READY:
                
                /**
                 * The user has either logged in (or declined to do so), and everything else 
                 * has finished preloading.
                 */

                if (NGIO.hasUser) {
                    /**
                     * The user is signed in!
                     * Show a friendly welcome message! You can get their user name via:
                     *   NGIO.user.name
                     */

                } else {
                    /**
                     * The user doesn't want to sign in and use your cool features.
                     */
                }

                /**
                 * You can close any 'please wait' messages now!
                 */

                break;
        }
    }
}
```  

**Note:** If the user isn't logged in, and you want to skip any API calls during gameplay, you can simply check if **NGIO.hasUser** is true or false.  

# Using Medals

To unlock a medal:  

```c#
// in your game code ...
StartCoroutine(NGIO.UnlockMedal(your_medal_id, OnMedalUnlocked));

// handler function
public void OnmedalUnlocked(NewgroundsIO.objects.Medal medal)
{
    /**
     * Show a medal popup.  You can figure out the ID of the medal that was unlocked via:
     *   medal.id
     */
}
```

To only unlock a medal if it's not already unlocked:  

```c#
// in your game code...
var medal = NGIO.GetMedal(your_medal_id);

if (!medal.unlocked) {
  StartCoroutine(medal.Unlock(OnMedalUnlocked));
}

// handler function
public void OnmedalUnlocked(NewgroundsIO.objects.Medal medal)
{
    /**
     * Show a medal popup.  You can figure out the ID of the medal that was unlocked via:
     *   medal.id
     */
}
```
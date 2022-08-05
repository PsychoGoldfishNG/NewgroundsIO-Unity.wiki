**File:** _[NGIO.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/src/NGIO.cs)_  
***Static Class***  
A static wrapper for the NewgroundsIO library.  
# Public Constants

## PERIOD_ALL_TIME  
_string: "A"_  

## PERIOD_CURRENT_MONTH  
_string: "M"_  

## PERIOD_CURRENT_WEEK  
_string: "W"_  

## PERIOD_CURRENT_YEAR  
_string: "Y"_  

## PERIOD_TODAY  
_string: "D"_  

## STATUS_CHECKING_LOCAL_VERSION  
_string: "checking-local-version"_  

## STATUS_EXCEEDED_MAX_ATTEMPTS  
_string: [NewgroundsIO.SessionState.EXCEEDED_MAX_ATTEMPTS](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.SessionState#exceeded_max_attempts)_  

## STATUS_INITIALIZED  
_string: "initialized"_  

## STATUS_ITEMS_PRELOADED  
_string: "items-preloaded"_  

## STATUS_LOCAL_VERSION_CHECKED  
_string: "local-version-checked"_  

## STATUS_LOGIN_CANCELLED  
_string: [NewgroundsIO.SessionState.LOGIN_CANCELLED](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.SessionState#login_cancelled)_  

## STATUS_LOGIN_FAILED  
_string: [NewgroundsIO.SessionState.LOGIN_FAILED](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.SessionState#login_failed)_  

## STATUS_LOGIN_REQUIRED  
_string: [NewgroundsIO.SessionState.LOGIN_REQUIRED](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.SessionState#login_required)_  

## STATUS_LOGIN_SUCCESSFUL  
_string: [NewgroundsIO.SessionState.LOGIN_SUCCESSFUL](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.SessionState#login_successful)_  

## STATUS_PRELOADING_ITEMS  
_string: "preloading-items"_  

## STATUS_READY  
_string: "ready"_  

## STATUS_SERVER_UNAVAILABLE  
_string: [NewgroundsIO.SessionState.SERVER_UNAVAILABLE](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.SessionState#server_unavailable)_  

## STATUS_SESSION_UNINITIALIZED  
_string: [NewgroundsIO.SessionState.SESSION_UNINITIALIZED](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.SessionState#session_uninitialized)_  

## STATUS_USER_LOGGED_OUT  
_string: [NewgroundsIO.SessionState.USER_LOGGED_OUT](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.SessionState#user_logged_out)_  

## STATUS_WAITING_FOR_SERVER  
_string: [NewgroundsIO.SessionState.WAITING_FOR_SERVER](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.SessionState#waiting_for_server)_  

## STATUS_WAITING_FOR_USER  
_string: [NewgroundsIO.SessionState.WAITING_FOR_USER](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.SessionState#waiting_for_user)_  

# Public Static Properties  

## **connectionIsReady**  
**Type:** _(bool)_  
Will be true if we've finished logging in and preloading data.  
## **gatewayVersion**  
**Type:** _(string)_  
The current version of the Newgrounds.io gateway.  
## **hasSession**  
**Type:** _(bool)_  
Returns true if we currently have a valid session ID.  
## **hasUser**  
**Type:** _(bool)_  
Returns true if we currently have a valid session ID.  
## **isDeprecated**  
**Type:** _(bool)_  
Will be set to true if this is an out-of-date copy of the game.  
## **isReady**  
**Type:** _(bool)_  
Will be true if we've called Init().  
## **lastBoardPosted**  
**Type:** _([NewgroundsIO.objects.ScoreBoard](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.ScoreBoard))_  
Stores the last scoreboard that was posted to.  
## **lastConnectionStatus**  
**Type:** _(string)_  
Contains the last connection status. Value will be one of the STATUS_XXXXX constants.  
## **lastDateTime**  
**Type:** _(string)_  
Stores the last DateTime that was loaded from the API.  
## **lastExecution**  
**Type:** _(DateTime)_  
The last time a component or queue was executed  
## **lastGetScoresResult**  
**Type:** _([NewgroundsIO.results.ScoreBoard.getScores](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.results.ScoreBoard.getScores))_  
Stores the last scores that were loaded.  
## **lastLoggedEvent**  
**Type:** _(string)_  
Stores the last event that was logged  
## **lastMedalUnlocked**  
**Type:** _([NewgroundsIO.objects.Medal](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Medal))_  
Stores the last medal that was unlocked.  
## **lastPingSuccess**  
**Type:** _(bool)_  
Stores wether the last server ping succeeded.  
## **lastSaveSlotLoaded**  
**Type:** _([NewgroundsIO.objects.SaveSlot](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.SaveSlot))_  
Stores the last saveSlot that had data loaded.  
## **lastSaveSlotSaved**  
**Type:** _([NewgroundsIO.objects.SaveSlot](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.SaveSlot))_  
Stores the last saveSlot that had data saved.  
## **lastScorePosted**  
**Type:** _([NewgroundsIO.objects.Score](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Score))_  
Stores the last score that was posted to.  
## **lastTimeStamp**  
**Type:** _(int)_  
Stores the last unix timestamp that was loaded API.  
## **legalHost**  
**Type:** _(bool)_  
Will be set to false if the local copy of the game is being hosted illegally.  
## **loginPageOpen**  
**Type:** _(bool)_  
Will be true if the user opened the login page via OpenLoginPage().  
## **medalScore**  
**Type:** _(int)_  
The user's overall Newgrounds medal score  
## **medals**  
**Type:** _(Dictionary<int, [NewgroundsIO.objects.Medal](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Medal)>)_  
A dictionary of any preloaded medals, keyed on medal ids  
## **newestVersion**  
**Type:** _(string)_  
This is the version number(string) of the newest available copy of the game.  
## **ngioCore**  
**Type:** _([NewgroundsIO.Core](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.Core))_  
A reference to the NewgroundsIO.Core instance created in Init().  
## **saveSlots**  
**Type:** _(Dictionary<int, [NewgroundsIO.objects.SaveSlot](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.SaveSlot)>)_  
A dictionary of any preloaded medals, keyed on the save slot number  
## **scoreBoards**  
**Type:** _(Dictionary<int, [NewgroundsIO.objects.ScoreBoard](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.ScoreBoard)>)_  
A dictionary of any preloaded medals, keyed on scoreboard ids  
## **session**  
**Type:** _([NewgroundsIO.objects.Session](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Session))_  
Contains all information about the current user session.  
## **sessionError**  
**Type:** _([NewgroundsIO.objects.Error](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Error))_  
Will be null unless there was an error in our session.  
## **user**  
**Type:** _([NewgroundsIO.objects.User](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.User))_  
Contains user information if the user is logged in. Otherwise null.  
# Public Static Methods  

**File:** _[NGIO.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/src/NGIO.cs)_  
***Static Class***  
A static wrapper for the NewgroundsIO library.  
# Public Constants

## PERIOD_ALL_TIME  
_string: "A"_  

## PERIOD_CURRENT_MONTH  
_string: "M"_  

## PERIOD_CURRENT_WEEK  
_string: "W"_  

## PERIOD_CURRENT_YEAR  
_string: "Y"_  

## PERIOD_TODAY  
_string: "D"_  

## STATUS_CHECKING_LOCAL_VERSION  
_string: "checking-local-version"_  

## STATUS_EXCEEDED_MAX_ATTEMPTS  
_string: [NewgroundsIO.SessionState.EXCEEDED_MAX_ATTEMPTS](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.SessionState#exceeded_max_attempts)_  

## STATUS_INITIALIZED  
_string: "initialized"_  

## STATUS_ITEMS_PRELOADED  
_string: "items-preloaded"_  

## STATUS_LOCAL_VERSION_CHECKED  
_string: "local-version-checked"_  

## STATUS_LOGIN_CANCELLED  
_string: [NewgroundsIO.SessionState.LOGIN_CANCELLED](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.SessionState#login_cancelled)_  

## STATUS_LOGIN_FAILED  
_string: [NewgroundsIO.SessionState.LOGIN_FAILED](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.SessionState#login_failed)_  

## STATUS_LOGIN_REQUIRED  
_string: [NewgroundsIO.SessionState.LOGIN_REQUIRED](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.SessionState#login_required)_  

## STATUS_LOGIN_SUCCESSFUL  
_string: [NewgroundsIO.SessionState.LOGIN_SUCCESSFUL](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.SessionState#login_successful)_  

## STATUS_PRELOADING_ITEMS  
_string: "preloading-items"_  

## STATUS_READY  
_string: "ready"_  

## STATUS_SERVER_UNAVAILABLE  
_string: [NewgroundsIO.SessionState.SERVER_UNAVAILABLE](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.SessionState#server_unavailable)_  

## STATUS_SESSION_UNINITIALIZED  
_string: [NewgroundsIO.SessionState.SESSION_UNINITIALIZED](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.SessionState#session_uninitialized)_  

## STATUS_USER_LOGGED_OUT  
_string: [NewgroundsIO.SessionState.USER_LOGGED_OUT](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.SessionState#user_logged_out)_  

## STATUS_WAITING_FOR_SERVER  
_string: [NewgroundsIO.SessionState.WAITING_FOR_SERVER](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.SessionState#waiting_for_server)_  

## STATUS_WAITING_FOR_USER  
_string: [NewgroundsIO.SessionState.WAITING_FOR_USER](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.SessionState#waiting_for_user)_  

## CancelLogin  
**CancelLogin**_()_  
## GetConnectionStatus  
**GetConnectionStatus**_(handler **Action<string>**)_  
## GetDateTime  
**GetDateTime**_(callback **int>**)_  
## GetMedal  
**GetMedal**_(medalID **int**)_  
## GetSaveSlot  
**GetSaveSlot**_(slotID **int**)_  
## GetSaveSlotData  
**GetSaveSlotData**_(slotID **int**, Action<string> callback ****)_  
## GetScoreBoard  
**GetScoreBoard**_(boardID **int**)_  
## GetScores  
**GetScores**_(boardID **int**, string period ****, string tag ****, bool social ****, Action<NewgroundsIO.objects.ScoreBoard ****, List<NewgroundsIO.objects.Score> ****, string ****, string ****, bool> callback ****)_  
## GetTotalSaveSlots  
**GetTotalSaveSlots**_()_  
## Init  
**Init**_(appID **string**, string aesKey ****, Dictionary<string ****, options **object>**)_  
## KeepSessionAlive  
**KeepSessionAlive**_()_  
## LoadAuthorUrl  
**LoadAuthorUrl**_()_  
## LoadMoreGames  
**LoadMoreGames**_()_  
## LoadNewgrounds  
**LoadNewgrounds**_()_  
## LoadOfficialUrl  
**LoadOfficialUrl**_()_  
## LoadReferral  
**LoadReferral**_(referralName **string**)_  
## LogEvent  
**LogEvent**_(eventName **string**, Action<string> callback ****)_  
## LogOut  
**LogOut**_()_  
## OpenLoginPage  
**OpenLoginPage**_()_  
## PostScore  
**PostScore**_(boardID **int**, int value ****, string tag ****, Action<NewgroundsIO.objects.ScoreBoard ****, callback **NewgroundsIO.objects.Score>**)_  
## SetSaveSlotData  
**SetSaveSlotData**_(slotID **int**, string data ****, Action<NewgroundsIO.objects.SaveSlot> callback ****)_  
## SkipLogin  
**SkipLogin**_()_  
## UnlockMedal  
**UnlockMedal**_(medalID **int**, Action<NewgroundsIO.objects.Medal> callback ****)_  

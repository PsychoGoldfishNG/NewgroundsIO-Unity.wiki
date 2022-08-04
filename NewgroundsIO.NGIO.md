**File:** _[NGIO.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/src/NGIO.cs)_  
***Static Class***  
A static wrapper for the NewgroundsIO library.  
# Public Constants

### PERIOD_ALL_TIME  
_string: undefined_  

### PERIOD_CURRENT_MONTH  
_string: undefined_  

### PERIOD_CURRENT_WEEK  
_string: undefined_  

### PERIOD_CURRENT_YEAR  
_string: undefined_  

### PERIOD_TODAY  
_string: undefined_  

### STATUS_CHECKING_LOCAL_VERSION  
_string: undefined_  

### STATUS_EXCEEDED_MAX_ATTEMPTS  
_string: undefined_  

### STATUS_INITIALIZED  
_string: undefined_  

### STATUS_ITEMS_PRELOADED  
_string: undefined_  

### STATUS_LOCAL_VERSION_CHECKED  
_string: undefined_  

### STATUS_LOGIN_CANCELLED  
_string: undefined_  

### STATUS_LOGIN_FAILED  
_string: undefined_  

### STATUS_LOGIN_REQUIRED  
_string: undefined_  

### STATUS_LOGIN_SUCCESSFUL  
_string: undefined_  

### STATUS_PRELOADING_ITEMS  
_string: undefined_  

### STATUS_READY  
_string: undefined_  

### STATUS_SERVER_UNAVAILABLE  
_string: undefined_  

### STATUS_SESSION_UNINITIALIZED  
_string: undefined_  

### STATUS_USER_LOGGED_OUT  
_string: undefined_  

### STATUS_WAITING_FOR_SERVER  
_string: undefined_  

### STATUS_WAITING_FOR_USER  
_string: undefined_  

# Public Static Variables  

### **Core** _(undefined)_  
A reference to the NewgroundsIO.Core instance created in Init().  
### **GatewayVersion** _(undefined)_  
The current version of the Newgrounds.io gateway.  
### **MedalScore** _(undefined)_  
### **Medals** _(Dictionary<, >)_  
### **SaveSlots** _(Dictionary<, >)_  
### **ScoreBoards** _(Dictionary<, >)_  
### **connectionIsReady** _(undefined)_  
Will be true if we've finished logging in and preloading data.  
### **hasSession** _(undefined)_  
Returns true if we currently have a valid session ID.  
### **hasUser** _(undefined)_  
Returns true if we currently have a valid session ID.  
### **isDeprecated** _(undefined)_  
Will be set to true if this is an out-of-date copy of the game.  
### **isReady** _(undefined)_  
Will be true if we've called Init().  
### **lastBoardPosted** _(undefined)_  
Stores the last scoreboard that was posted to.  
### **lastConnectionStatus** _(undefined)_  
Contains the last connection status. Value will be one of the STATUS_XXXXX constants.  
### **lastDateTime** _(undefined)_  
Stores the last DateTime that was loaded from the API.  
### **lastExecution** _(undefined)_  
### **lastGetScoresResult** _(undefined)_  
Stores the last scores that were loaded.  
### **lastLoggedEvent** _(undefined)_  
Stores the last event that was logged  
### **lastMedalUnlocked** _(undefined)_  
Stores the last medal that was unlocked.  
### **lastPingSuccess** _(undefined)_  
Stores wether the last server ping succeeded.  
### **lastSaveSlotLoaded** _(undefined)_  
Stores the last saveSlot that had data loaded.  
### **lastSaveSlotSaved** _(undefined)_  
Stores the last saveSlot that had data saved.  
### **lastScorePosted** _(undefined)_  
Stores the last score that was posted to.  
### **lastTimeStamp** _(undefined)_  
Stores the last unix timestamp that was loaded API.  
### **legalHost** _(undefined)_  
Will be set to false if the local copy of the game is being hosted illegally.  
### **loginPageOpen** _(undefined)_  
Will be true if the user opened the login page via OpenLoginPage().  
### **newestVersion** _(undefined)_  
This is the version number(string) of the newest available copy of the game.  
### **session** _(undefined)_  
Contains all information about the current user session.  
### **sessionError** _(undefined)_  
Will be null unless there was an error in our session.  
### **user** _(undefined)_  
Contains user information if the user is logged in. Otherwise null.  

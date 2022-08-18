**File:** _[/Core.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/Runtime/Scripts/NewgroundsIO/Core.cs)_  
***Static Class***  
Contains a bunch of constants representing the different states a user session can be in.This is used by the NewgroundsIO.objects.Session object  
# Public Constants

## EXCEEDED_MAX_ATTEMPTS  
_string: "exceeded-max-attempts"_  

## LOGIN_CANCELLED  
_string: "login-cancelled"_  

## LOGIN_FAILED  
_string: "login-failed"_  

## LOGIN_REQUIRED  
_string: "login-required"_  

## LOGIN_SUCCESSFUL  
_string: "login-successful"_  

## SERVER_UNAVAILABLE  
_string: "server-unavailable"_  

## SESSION_UNINITIALIZED  
_string: "session-uninitialized"_  

## USER_LOGGED_OUT  
_string: "user-logged-out"_  

## WAITING_FOR_SERVER  
_string: "waiting-for-server"_  

## WAITING_FOR_USER  
_string: "waiting-for-user"_  

# Public Static Variables  

## **SESSION_WAITING**  
**Type:** _(List<string>)_  
States in this list are considered "waiting". You don't need to make any API calls during these.  

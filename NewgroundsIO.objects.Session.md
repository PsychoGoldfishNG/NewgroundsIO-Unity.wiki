**File:** _[\objects\Session.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/src/NewgroundsIO/\objects\Session.cs)_  
**Extends:** _[NewgroundsIO.BaseObject](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseObject)_  
Contains information about the current user session.  
# Public Properties  

## **expired**  
**Type:** _(bool)_  
If true, the session_id is expired. Use App.startSession to get a new one.  
## **id**  
**Type:** _(string)_  
A unique session identifier  
## **passport_url**  
**Type:** _(string)_  
If the session has no associated user but is not expired, this property will provide a URL that can be used to sign the user in.  
## **remember**  
**Type:** _(bool)_  
If true, the user would like you to remember their session id.  
## **status**  
**Type:** _(string)_  
The current state of this session.  
## **user**  
**Type:** _([NewgroundsIO.objects.User](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.User))_  
If the user has not signed in, or granted access to your app, this will be null  
## **waiting**  
**Type:** _(bool)_  
Returns true if the current state is a waiting state.  
# Public Methods  

## CancelLogin  
void **CancelLogin**_(string **newStatus** = [NewgroundsIO.SessionState.LOGIN_CANCELLED](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.SessionState))_  
  
Cancels a pending login attempt.

**Parameters:**  
* **newStatus** _(string)_\
An optional status code to use if LOGIN_CANCELLED is insufficient.  

## OnCheckSession  
void **OnCheckSession**_([NewgroundsIO.objects.Response](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Response) **response**)_  
  
**Parameters:**  
* **response** _([NewgroundsIO.objects.Response](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Response))_  

## OpenLoginPage  
void **OpenLoginPage**_()_  
  
Opens the Newgrounds Passport login page in a new browser tab

## Session  
constructor **Session**_()_  
  
Constructor

**Returns constructor**  
## clone  
NewgroundsIO.objects.Session **clone**_([NewgroundsIO.objects.Session](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Session) **cloneTo** = null)_  
  
Clones the properties of this object to another (or new) object.

**Parameters:**  
* **cloneTo** _([NewgroundsIO.objects.Session](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Session))_\
An object to clone properties to. If null, a new instance will be created.  

**Returns [NewgroundsIO.objects.Session](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Session)**  
The object that was cloned to.  
## statusChanged { get { return  
bool **statusChanged { get { return**_(this._lastStatus **!** = this.status)_  
  
This will return true if the status has changed since the last time Update() was called.

**Parameters:**  
* **!** _(this._lastStatus)_  

**Returns bool**  
# Public Coroutines  

## LogOut  
IEnumerator **LogOut**_(Action<[NewgroundsIO.objects.Session](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Session)> **callback** = null)_  
  
Logs the user out of their current session, locally and on the server, then calls a function when complete.

**Parameters:**  
* **callback** _(Action<[NewgroundsIO.objects.Session](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Session)>)_\
The callback function.  

## Update  
IEnumerator **Update**_(Action<[NewgroundsIO.objects.Session](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Session)> **callback** = null)_  
  
Call this to update the session process and call a function if there are any changes.

**Parameters:**  
* **callback** _(Action<[NewgroundsIO.objects.Session](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Session)>)_\
The callback function.  

## StartSession  
IEnumerator **StartSession**_()_  
  
This will reset our current session object, then make the API call to get a new session.

## CheckSession  
IEnumerator **CheckSession**_()_  
  
## EndSession  
IEnumerator **EndSession**_()_  
  
This will end the current session on the server


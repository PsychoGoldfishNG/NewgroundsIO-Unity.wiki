**File:** _[Core.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/src/Core.cs)_  
A class that handles all Newgrounds.io server communication and object serialization/deserialization.  
# Public Constants

## GATEWAY_URI  
The URI to v3 of the Newgrounds.io gateway.  
_string: "https://www.newgrounds.io/gateway_v3.php"_  

# Public Properties  

## **appID**  
**Type:** _(string)_  
The App ID from your App Settings page.  
## **debug**  
**Type:** _(bool)_  
Set to true to enable debug mode.  
## **hasQueue**  
**Type:** _(bool)_  
Returns true if any components are in the execute queue.  
## **host**  
**Type:** _(string)_  
Returns the host domain in WebGL builds.  
## **session**  
**Type:** _([NewgroundsIO.objects.Session](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Session))_  
The user session object.  
## **user**  
**Type:** _([NewgroundsIO.objects.User](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.User))_  
The active user object.  
# Public Variables  

## **ServerResponseDelegate ServerResponse;**  
**Type:** _(event)_  
An event to be dispatched whenever the server responds to a call.  
## **componentQueue**  
**Type:** _(List<[NewgroundsIO.BaseComponent](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseComponent)>)_  
A list of pending components to be called via ExecuteQueue.  
## **uriParams**  
**Type:** _(Dictionary<string, string>)_  
An index of any parameters set in the current URL's query string.  
# Public Methods  

## Core  
constructor **Core**_(string **appID**, string **aesKey**)_  
  
Constructor

**Parameters:**  
* **appID** _(string)_\
The App ID from your Newgrounds project App Settings page.  

* **aesKey** _(string)_\
The AES-128 encryption key from your Newgrounds project App Settings page.  

**Returns constructorvoid**  
## Encrypt  
string **Encrypt**_(string **jsonString**)_  
  
Encrypts a JSON-encoded string and encodes it to a base64 string.

**Parameters:**  
* **jsonString** _(string)_\
The encoded JSON string to encrypt.  

**Returns stringvoid**  
## ExecuteComponent  
IEnumerator **ExecuteComponent**_([NewgroundsIO.BaseComponent](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseComponent) **component**, Action<[NewgroundsIO.objects.Response](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Response)> **callback**)_  
  
Executes a component on the server, then passes the response to a callback function.

**Parameters:**  
* **component** _([NewgroundsIO.BaseComponent](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseComponent))_\
The component object you want to execute.  

* **callback** _(Action<[NewgroundsIO.objects.Response](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Response)>)_\
The function to call when the server responds.  

**Returns IEnumeratorvoid**  
## ExecuteQueue  
IEnumerator **ExecuteQueue**_(Action<[NewgroundsIO.objects.Response](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Response)> **callback**)_  
  
Executes a list of queued component objects, then passes the response to a callback function.

**Parameters:**  
* **callback** _(Action<[NewgroundsIO.objects.Response](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Response)>)_\
The function to call when the server responds.  

**Returns IEnumeratorvoid**  
## GetUriParam  
string **GetUriParam**_(string **param**)_  
  
Gets a query parameter value from the URI hosting this game.

**Parameters:**  
* **param** _(string)_\
The parameter you want to get a value for.  

**Returns stringvoid**  
## LoadComponent  
void **LoadComponent**_([NewgroundsIO.BaseComponent](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseComponent) **component**)_  
  
Executes a component in a new browser tab. Typically used for Loader components.

**Parameters:**  
* **component** _([NewgroundsIO.BaseComponent](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseComponent))_\
The component you want to load.  

**Returns voidvoid**  
## QueueComponent  
void **QueueComponent**_([NewgroundsIO.BaseComponent](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseComponent) **component**)_  
  
Adds a component to the execution queue (use ExecuteQueue to complete).

**Parameters:**  
* **component** _([NewgroundsIO.BaseComponent](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseComponent))_\
The component object to queue  

**Returns voidvoid**  
## SetEcho  
void **SetEcho**_(string **echo**)_  
  
Used to attach a string that will be echo'd back in the Response object from the next component or queue execution.

**Parameters:**  
* **echo** _(string)_  

**Returns voidvoid**  

**File:** _[objects\Request.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/src/objects\Request.cs)_  
**Extends:** _[NewgroundsIO.BaseObject](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseObject)_  
A top-level wrapper containing any information needed to authenticate the application/user and any component calls being made.  
# Public Properties  

## **app_id**  
**Type:** _(string)_  
Your application's unique ID.  
## **debug**  
**Type:** _(bool)_  
If set to true, calls will be executed in debug mode.  
## **echo**  
**Type:** _(object)_  
An optional value that will be returned, verbatim, in the #Response object.  
## **execute**  
**Type:** _([NewgroundsIO.ExecuteWrapper](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.ExecuteWrapper))_  
An ExecuteWrapper object to run in this request.  
## **executeList**  
**Type:** _(List<[NewgroundsIO.ExecuteWrapper](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.ExecuteWrapper)>)_  
A list of ExecuteWrapper objects to run in this request (if executing a queue).  
## **isList**  
**Type:** _(bool)_  
If this is a list of queued components, this will be true.  
## **session_id**  
**Type:** _(string)_  
An optional login session id.  
# Public Methods  

## Request  
constructor **Request**_()_  
  
Constructor

**Returns constructorvoid**  
## RequiresSession  
void **RequiresSession**_(bool **require**)_  
  
Tells this request if a valid user session is required to execute one or more components.

**Parameters:**  
* **require** _(bool)_\
Set to true if a component requires a session.  

**Returns voidvoid**  
## SetCore  
void **SetCore**_(Core **ngio**)_  
  
Links a Core to this request and extracts it's app ID.

**Parameters:**  
* **ngio** _(Core)_\
The Core instance.  

**Returns voidvoid**  
## clone  
NewgroundsIO.objects.Request **clone**_([NewgroundsIO.objects.Request](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Request) **cloneTo**)_  
  
Clones the properties of this object to another (or new) object.

**Parameters:**  
* **cloneTo** _([NewgroundsIO.objects.Request](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Request))_\
An object to clone properties to. If null, a new instance will be created.  

**Returns [NewgroundsIO.objects.Requestvoid](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Request)**  
The object that was cloned to.  

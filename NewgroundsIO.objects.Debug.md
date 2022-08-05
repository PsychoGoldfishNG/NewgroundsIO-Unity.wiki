**File:** _[\objects\Debug.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/src/NewgroundsIO/\objects\Debug.cs)_  
**Extends:** _[NewgroundsIO.BaseObject](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseObject)_  
Contains extra debugging information.  
# Public Properties  

## **exec_time**  
**Type:** _(string)_  
The time, in milliseconds, that it took to execute a request.  
## **request**  
**Type:** _([NewgroundsIO.objects.Request](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Request))_  
A copy of the request object that was posted to the server.  
# Public Methods  

## Debug  
constructor **Debug**_()_  
  
Constructor

**Returns constructor**  
## clone  
NewgroundsIO.objects.Debug **clone**_([NewgroundsIO.objects.Debug](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Debug) **cloneTo** = null)_  
  
Clones the properties of this object to another (or new) object.

**Parameters:**  
* **cloneTo** _([NewgroundsIO.objects.Debug](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Debug))_\
An object to clone properties to. If null, a new instance will be created.  

**Returns [NewgroundsIO.objects.Debug](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Debug)**  
The object that was cloned to.  

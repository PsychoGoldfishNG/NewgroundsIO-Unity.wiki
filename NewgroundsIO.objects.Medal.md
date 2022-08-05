**File:** _[\objects\Medal.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/src/NewgroundsIO/\objects\Medal.cs)_  
**Extends:** _[NewgroundsIO.BaseObject](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseObject)_  
Contains information about a medal.  
# Public Properties  

## **description**  
**Type:** _(string)_  
A short description of the medal.  
## **difficulty**  
**Type:** _(int)_  
The difficulty id of the medal.  
## **icon**  
**Type:** _(string)_  
The URL for the medal's icon.  
## **id**  
**Type:** _(int)_  
The numeric ID of the medal.  
## **name**  
**Type:** _(string)_  
The name of the medal.  
## **secret**  
**Type:** _(bool)_  
## **unlocked**  
**Type:** _(bool)_  
This will only be set if a valid user session exists.  
## **value**  
**Type:** _(int)_  
The medal's point value.  
# Public Methods  

## Medal  
constructor **Medal**_()_  
  
Constructor

**Returns constructor**  
## clone  
NewgroundsIO.objects.Medal **clone**_([NewgroundsIO.objects.Medal](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Medal) **cloneTo** = null)_  
  
Clones the properties of this object to another (or new) object.

**Parameters:**  
* **cloneTo** _([NewgroundsIO.objects.Medal](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Medal))_\
An object to clone properties to. If null, a new instance will be created.  

**Returns [NewgroundsIO.objects.Medal](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Medal)**  
The object that was cloned to.  
# Public Coroutines  

## Unlock  
IEnumerator **Unlock**_(Action<[NewgroundsIO.objects.Response](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Response)> **callback** = null)_  
  
Unlocks this medal, then fires a callback.

**Parameters:**  
* **callback** _(Action<[NewgroundsIO.objects.Response](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Response)>)_  


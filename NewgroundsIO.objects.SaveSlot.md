**File:** _[objects\SaveSlot.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/src/objects\SaveSlot.cs)_  
**Extends:** _[NewgroundsIO.BaseObject](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseObject)_  
Contains information about a CloudSave slot.  
# Public Properties  

## **datetime**  
**Type:** _(string)_  
A date and time (in ISO 8601 format) representing when this slot was last saved.  
## **hasData**  
**Type:** _(bool)_  
This will be true if this save slot has any saved data  
## **id**  
**Type:** _(int)_  
The slot number.  
## **size**  
**Type:** _(int)_  
The size of the save data in bytes.  
## **timestamp**  
**Type:** _(int)_  
A unix timestamp representing when this slot was last saved.  
## **url**  
**Type:** _(string)_  
The URL containing the actual save data for this slot, or null if this slot has no data.  
# Public Methods  

## GetData  
IEnumerator **GetData**_(Action<string> **callback**)_  
  
Loads the save file for this slot then passes its contents to a callback function.

**Parameters:**  
* **callback** _(Action<string>)_\
The callback function  

**Returns IEnumeratorvoid**  
## GetDateTime  
DateTime **GetDateTime**_()_  
  
Returns the datetime value as an actual DateTime

**Returns DateTimevoid**  
## SaveSlot  
constructor **SaveSlot**_()_  
  
Constructor

**Returns constructorvoid**  
## SetData  
IEnumerator **SetData**_(string **data**, Action<[NewgroundsIO.objects.Response](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Response)> **callback**)_  
  
Saves string data to a file associated with this slot, and calls a function when complete.

**Parameters:**  
* **data** _(string)_\
The data you want to save (needs to be serialized to a string).  

* **callback** _(Action<[NewgroundsIO.objects.Response](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Response)>)_\
The callback function  

**Returns IEnumeratorvoid**  
## clone  
NewgroundsIO.objects.SaveSlot **clone**_([NewgroundsIO.objects.SaveSlot](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.SaveSlot) **cloneTo**)_  
  
Clones the properties of this object to another (or new) object.

**Parameters:**  
* **cloneTo** _([NewgroundsIO.objects.SaveSlot](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.SaveSlot))_\
An object to clone properties to. If null, a new instance will be created.  

**Returns [NewgroundsIO.objects.SaveSlotvoid](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.SaveSlot)**  
The object that was cloned to.  

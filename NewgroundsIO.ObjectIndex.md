**File:** _[/objects/ObjectIndex.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/Runtime/Scripts/NewgroundsIO/objects/ObjectIndex.cs)_  
A class used to get object/component/result instances from a string name and deserialized JSON properties.  
# Public Static Methods  

## CreateComponent  
NewgroundsIO.BaseComponent **CreateComponent**_(string **name**, object **json**)_  
  
Handles creation of NewgroundsIO.BaseComponent subclasses.

**Parameters:**  
* **name** _(string)_\
The object's name/type.  

* **json** _(object)_\
The values to apply to the object.  

**Returns [NewgroundsIO.BaseComponent](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseComponent)**  
A subclass instance, cast back to NewgroundsIO.BaseComponent  
## CreateObject  
NewgroundsIO.BaseObject **CreateObject**_(string **name**, object **json**)_  
  
Handles creation of NewgroundsIO.BaseObject subclasses.

**Parameters:**  
* **name** _(string)_\
The object's name/type.  

* **json** _(object)_\
The values to apply to the object.  

**Returns [NewgroundsIO.BaseObject](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseObject)**  
A subclass instance, cast back to NewgroundsIO.BaseObject  
## CreateResult  
NewgroundsIO.BaseResult **CreateResult**_(string **name**, object **json**)_  
  
Handles creation of NewgroundsIO.BaseResult subclasses.

**Parameters:**  
* **name** _(string)_\
The object's name/type.  

* **json** _(object)_\
The values to apply to the object.  

**Returns [NewgroundsIO.BaseResult](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseResult)**  
A subclass instance, cast back to NewgroundsIO.BaseResult  

**File:** _[objects\ObjectIndex.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/src/objects\ObjectIndex.cs)_  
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

## CreateObject  
NewgroundsIO.BaseObject **CreateObject**_(string **name**, object **json**)_  
  
Handles creation of NewgroundsIO.BaseObject subclasses.

**Parameters:**  
* **name** _(string)_\
The object's name/type.  

* **json** _(object)_\
The values to apply to the object.  

## CreateResult  
NewgroundsIO.BaseResult **CreateResult**_(string **name**, object **json**)_  
  
Handles creation of NewgroundsIO.BaseResult subclasses.

**Parameters:**  
* **name** _(string)_\
The object's name/type.  

* **json** _(object)_\
The values to apply to the object.  


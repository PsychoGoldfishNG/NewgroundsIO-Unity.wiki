**File:** _[Core.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/src/Core.cs)_  
A base for every object, component and response.  
# Public Static Methods  

## GetPropValue  
object **GetPropValue**_(object **obj**, string **prop**)_  
  
Extracts the value of a property from an object by name.

**Parameters:**  
* **obj** _(object)_\
The object you are extracting from.  

* **prop** _(string)_\
The name of the property to extract.  

**Returns objectvoid**  
# Public Variables  

## **type**  
**Type:** _(string)_  
Used to tell serialization that this is an object model.  
# Public Methods  

## AddToPropertyList  
void **AddToPropertyList**_(string **propName**, [NewgroundsIO.BaseObject](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseObject) **obj**)_  
  
Some objects have list-based properties. Override this to handle those as needed.

**Parameters:**  
* **propName** _(string)_\
The name of the property.  

* **obj** _([NewgroundsIO.BaseObject](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseObject))_\
The object to be added to a list.  

**Returns voidvoid**  
## FromJSON  
void **FromJSON**_(object **json**)_  
  
Processes deserialized JSON object to fill this object's properties

**Parameters:**  
* **json** _(object)_  

**Returns voidvoid**  
## IsValid  
bool **IsValid**_()_  
  
Returns true if all required properties are set.

**Returns boolvoid**  
## SetCore  
void **SetCore**_(Core **ngio**)_  
  
Recursively links a core instance.

**Parameters:**  
* **ngio** _(Core)_\
The core instance to link to this object.  

**Returns voidvoid**  
## SetCoreOnLists  
void **SetCoreOnLists**_([NewgroundsIO.Core](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.Core) **ngio**)_  
  
Override this to handle linking the core to objects contained in lists or dictionaries

**Parameters:**  
* **ngio** _([NewgroundsIO.Core](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.Core))_  

**Returns voidvoid**  
## SetPropertyCustom  
bool **SetPropertyCustom**_(string **propName**, JObject **jsonObj**)_  
  
Some object properties need custom processing. Override this to handle those as needed.

**Parameters:**  
* **propName** _(string)_\
The name of the property.  

* **jsonObj** _(JObject)_\
A JObject waiting to be deserialized.  

**Returns boolvoid**  
## ToJSON  
string **ToJSON**_()_  
  
Serializes this object to a JSON string

**Returns stringvoid**  

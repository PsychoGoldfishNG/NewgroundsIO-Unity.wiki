**File:** _[\components\Loader\loadOfficialUrl.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/src/NewgroundsIO/\components\Loader\loadOfficialUrl.cs)_  
**Extends:** _[NewgroundsIO.BaseComponent](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseComponent)_  
Loads the official URL where the latest version of your app can be found (as defined in your "Official URLs" settings), and logs a referral to your API stats.  
# Public Properties  

## **log_stat**  
**Type:** _(bool)_  
Set this to false to skip logging this as a referral event.  
## **redirect**  
**Type:** _(bool)_  
Set this to false to get a JSON response containing the URL instead of doing an actual redirect.  
# Public Methods  

## clone  
NewgroundsIO.components.Loader.loadOfficialUrl **clone**_([NewgroundsIO.components.Loader.loadOfficialUrl](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.components.Loader.loadOfficialUrl) **cloneTo** = null)_  
  
Clones the properties of this object to another (or new) object.

**Parameters:**  
* **cloneTo** _([NewgroundsIO.components.Loader.loadOfficialUrl](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.components.Loader.loadOfficialUrl))_\
An object to clone properties to. If null, a new instance will be created.  

**Returns [NewgroundsIO.components.Loader.loadOfficialUrl](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.components.Loader.loadOfficialUrl)**  
The object that was cloned to.  
## loadOfficialUrl  
constructor **loadOfficialUrl**_()_  
  
Constructor

**Returns constructor**  

**File:** _[\components\Loader\loadMoreGames.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/src/NewgroundsIO/\components\Loader\loadMoreGames.cs)_  
**Extends:** _[NewgroundsIO.BaseComponent](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseComponent)_  
Loads the Newgrounds game portal, and logs the referral to your API stats.  
# Public Properties  

## **log_stat**  
**Type:** _(bool)_  
Set this to false to skip logging this as a referral event.  
## **redirect**  
**Type:** _(bool)_  
Set this to false to get a JSON response containing the URL instead of doing an actual redirect.  
# Public Methods  

## clone  
NewgroundsIO.components.Loader.loadMoreGames **clone**_([NewgroundsIO.components.Loader.loadMoreGames](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.components.Loader.loadMoreGames) **cloneTo** = null)_  
  
Clones the properties of this object to another (or new) object.

**Parameters:**  
* **cloneTo** _([NewgroundsIO.components.Loader.loadMoreGames](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.components.Loader.loadMoreGames))_\
An object to clone properties to. If null, a new instance will be created.  

**Returns [NewgroundsIO.components.Loader.loadMoreGames](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.components.Loader.loadMoreGames)**  
The object that was cloned to.  
## loadMoreGames  
constructor **loadMoreGames**_()_  
  
Constructor

**Returns constructor**  

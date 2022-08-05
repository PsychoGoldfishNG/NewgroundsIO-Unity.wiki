**File:** _[\objects\User.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/src/NewgroundsIO/\objects\User.cs)_  
**Extends:** _[NewgroundsIO.BaseObject](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseObject)_  
Contains information about a user.  
# Public Properties  

## **icons**  
**Type:** _([NewgroundsIO.objects.UserIcons](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.UserIcons))_  
The user's icon images.  
## **id**  
**Type:** _(int)_  
The user's numeric ID.  
## **name**  
**Type:** _(string)_  
The user's textual name.  
## **supporter**  
**Type:** _(bool)_  
Returns true if the user has a Newgrounds Supporter upgrade.  
# Public Methods  

## User  
constructor **User**_()_  
  
Constructor

**Returns constructor**  
## clone  
NewgroundsIO.objects.User **clone**_([NewgroundsIO.objects.User](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.User) **cloneTo** = null)_  
  
Clones the properties of this object to another (or new) object.

**Parameters:**  
* **cloneTo** _([NewgroundsIO.objects.User](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.User))_\
An object to clone properties to. If null, a new instance will be created.  

**Returns [NewgroundsIO.objects.User](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.User)**  
The object that was cloned to.  

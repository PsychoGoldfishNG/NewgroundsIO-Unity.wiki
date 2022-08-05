**File:** _[\objects\Score.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/src/NewgroundsIO/\objects\Score.cs)_  
**Extends:** _[NewgroundsIO.BaseObject](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseObject)_  
Contains information about a score posted to a scoreboard.  
# Public Properties  

## **formatted_value**  
**Type:** _(string)_  
The score value in the format selected in your scoreboard settings.  
## **tag**  
**Type:** _(string)_  
The tag attached to this score (if any).  
## **user**  
**Type:** _([NewgroundsIO.objects.User](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.User))_  
The user who earned score. If this property is absent, the score belongs to the active user.  
## **value**  
**Type:** _(int)_  
The integer value of the score.  
# Public Methods  

## Score  
constructor **Score**_()_  
  
Constructor

**Returns constructor**  
## clone  
NewgroundsIO.objects.Score **clone**_([NewgroundsIO.objects.Score](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Score) **cloneTo** = null)_  
  
Clones the properties of this object to another (or new) object.

**Parameters:**  
* **cloneTo** _([NewgroundsIO.objects.Score](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Score))_\
An object to clone properties to. If null, a new instance will be created.  

**Returns [NewgroundsIO.objects.Score](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Score)**  
The object that was cloned to.  

**File:** _[results\ScoreBoard\getScores.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/src/results\ScoreBoard\getScores.cs)_  
**Extends:** _[NewgroundsIO.BaseResult](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseResult)_  
# Public Properties  

## **limit**  
**Type:** _(int)_  
The query skip that was used.  
## **period**  
**Type:** _(string)_  
The time-frame the scores belong to. See notes for acceptable values.  
## **scoreboard**  
**Type:** _([NewgroundsIO.objects.ScoreBoard](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.ScoreBoard))_  
The #ScoreBoard being queried.  
## **scores**  
**Type:** _(List<[NewgroundsIO.objects.Score](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Score)>)_  
An array of #Score objects.  
## **social**  
**Type:** _(bool)_  
Will return true if scores were loaded in social context ('social' set to true and a session or 'user' were provided).  
## **user**  
**Type:** _([NewgroundsIO.objects.User](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.User))_  
The #User the score list is associated with (either as defined in the 'user' param, or extracted from the current session when 'social' is set to true)  
# Public Methods  

## AddToPropertyList  
void **AddToPropertyList**_(string **propName**, [NewgroundsIO.BaseObject](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseObject) **obj**)_  
  
Adds objects to their associated lists and casts them to their appropriate class.

**Parameters:**  
* **propName** _(string)_  

* **obj** _([NewgroundsIO.BaseObject](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseObject))_  

**Returns voidvoid**  
## SetCoreOnLists  
void **SetCoreOnLists**_([NewgroundsIO.Core](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.Core) **ngio**)_  
  
Links a Core instance to every object in our object lists.

**Parameters:**  
* **ngio** _([NewgroundsIO.Core](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.Core))_  

**Returns voidvoid**  
## clone  
NewgroundsIO.results.ScoreBoard.getScores **clone**_([NewgroundsIO.results.ScoreBoard.getScores](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.results.ScoreBoard.getScores) **cloneTo**)_  
  
Clones the properties of this object to another (or new) object.

**Parameters:**  
* **cloneTo** _([NewgroundsIO.results.ScoreBoard.getScores](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.results.ScoreBoard.getScores))_\
An object to clone properties to. If null, a new instance will be created.  

**Returns [NewgroundsIO.results.ScoreBoard.getScoresvoid](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.results.ScoreBoard.getScores)**  
The object that was cloned to.  
## getScores  
constructor **getScores**_()_  
  
Constructor

**Returns constructorvoid**  

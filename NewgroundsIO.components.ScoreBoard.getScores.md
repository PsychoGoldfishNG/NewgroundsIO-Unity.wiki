**File:** _[\components\ScoreBoard\getScores.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/src/NewgroundsIO/\components\ScoreBoard\getScores.cs)_  
**Extends:** _[NewgroundsIO.BaseComponent](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseComponent)_  
Loads a list of #Score objects from a scoreboard. Use 'skip' and 'limit' for getting different pages.  
# Public Properties  

## **id**  
**Type:** _(int)_  
The numeric ID of the scoreboard.  
## **limit**  
**Type:** _(int)_  
An integer indicating the number of scores to include in the list. Default = 10.  
## **period**  
**Type:** _(string)_  
The time-frame to pull scores from (see notes for acceptable values).  
## **skip**  
**Type:** _(int)_  
An integer indicating the number of scores to skip before starting the list. Default = 0.  
## **social**  
**Type:** _(bool)_  
If set to true, only social scores will be loaded (scores by the user and their friends). This param will be ignored if there is no valid session id and the 'user' param is absent.  
## **tag**  
**Type:** _(string)_  
A tag to filter results by.  
## **user**  
**Type:** _(object)_  
A user's ID or name. If 'social' is true, this user and their friends will be included. Otherwise, only scores for this user will be loaded. If this param is missing and there is a valid session id, that user will be used by default.  
# Public Methods  

## clone  
NewgroundsIO.components.ScoreBoard.getScores **clone**_([NewgroundsIO.components.ScoreBoard.getScores](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.components.ScoreBoard.getScores) **cloneTo** = null)_  
  
Clones the properties of this object to another (or new) object.

**Parameters:**  
* **cloneTo** _([NewgroundsIO.components.ScoreBoard.getScores](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.components.ScoreBoard.getScores))_\
An object to clone properties to. If null, a new instance will be created.  

**Returns [NewgroundsIO.components.ScoreBoard.getScores](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.components.ScoreBoard.getScores)**  
The object that was cloned to.  
## getScores  
constructor **getScores**_()_  
  
Constructor

**Returns constructor**  

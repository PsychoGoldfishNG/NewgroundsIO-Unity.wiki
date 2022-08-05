**File:** _[\objects\ScoreBoard.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/src/NewgroundsIO/\objects\ScoreBoard.cs)_  
**Extends:** _[NewgroundsIO.BaseObject](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseObject)_  
Contains information about a scoreboard.  
# Public Properties  

## **id**  
**Type:** _(int)_  
The numeric ID of the scoreboard.  
## **name**  
**Type:** _(string)_  
The name of the scoreboard.  
# Public Methods  

## ScoreBoard  
constructor **ScoreBoard**_()_  
  
Constructor

**Returns constructor**  
## clone  
NewgroundsIO.objects.ScoreBoard **clone**_([NewgroundsIO.objects.ScoreBoard](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.ScoreBoard) **cloneTo** = null)_  
  
Clones the properties of this object to another (or new) object.

**Parameters:**  
* **cloneTo** _([NewgroundsIO.objects.ScoreBoard](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.ScoreBoard))_\
An object to clone properties to. If null, a new instance will be created.  

**Returns [NewgroundsIO.objects.ScoreBoard](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.ScoreBoard)**  
The object that was cloned to.  
# Public Coroutines  

## GetScores  
IEnumerator **GetScores**_(string **period** = "D", string **tag** = null, bool **social** = false, int **skip** = 0, int **limit** = 10, Action<[NewgroundsIO.objects.Response](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Response)> **callback** = null)_  
  
Gets a list of scores from his board.

**Parameters:**  
* **period** _(string)_\
The overall period to retrieve from. Can be D, W, M, Y or A  

* **tag** _(string)_\
An optional tag to filter on. Use null to skip filtering.  

* **social** _(bool)_\
Set to true to only see scores from friends.  

* **skip** _(int)_\
The number of scores to skip.  

* **limit** _(int)_\
The total number of scores to load.  

* **callback** _(Action<[NewgroundsIO.objects.Response](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Response)>)_\
A function to call once the scores have loaded.  

## PostScore  
IEnumerator **PostScore**_(int **value**, string **tag** = null, Action<[NewgroundsIO.objects.Response](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Response)> **callback** = null)_  
  
Posts a score to this board.

**Parameters:**  
* **value** _(int)_\
The score value to post.  

* **tag** _(string)_\
An optional tag to filter on. Use null to skip filtering.  

* **callback** _(Action<[NewgroundsIO.objects.Response](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Response)>)_\
A function to call once the score has posted.  


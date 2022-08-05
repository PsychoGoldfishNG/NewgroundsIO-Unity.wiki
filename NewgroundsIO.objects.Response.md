**File:** _[objects\Response.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/src/objects\Response.cs)_  
**Extends:** _[NewgroundsIO.BaseObject](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseObject)_  
Contains all return output from an API request.  
# Public Properties  

## **api_version**  
**Type:** _(string)_  
If there was an error, this will contain the current version number of the API gateway.  
## **app_id**  
**Type:** _(string)_  
Your application's unique ID  
## **debug**  
**Type:** _([NewgroundsIO.objects.Debug](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Debug))_  
Contains extra information you may need when debugging (debug mode only).  
## **echo**  
**Type:** _(object)_  
If you passed an 'echo' value in your request object, it will be echoed here.  
## **error**  
**Type:** _([NewgroundsIO.objects.Error](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Error))_  
This will contain any error info if the success property is false.  
## **help_url**  
**Type:** _(string)_  
If there was an error, this will contain the URL for our help docs.  
## **isList**  
**Type:** _(bool)_  
If this is a list of queued responses, this will be true.  
## **result**  
**Type:** _([NewgroundsIO.BaseResult](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseResult))_  
## **resultList**  
**Type:** _(List<[NewgroundsIO.BaseResult](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseResult)>)_  
[object Object]  
## **success**  
**Type:** _(bool)_  
If false, there was a problem with your 'request' object. Details will be in the error property.  
# Public Methods  

## Response  
constructor **Response**_()_  
  
Constructor

**Returns constructorvoid**  
## SetCoreOnLists  
void **SetCoreOnLists**_([NewgroundsIO.Core](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.Core) **ngio**)_  
  
This override will link a Core instance to every result in the resultList.

**Parameters:**  
* **ngio** _([NewgroundsIO.Core](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.Core))_  

**Returns voidvoid**  
## SetResults  
void **SetResults**_(JObject **jObj**)_  
  
**Parameters:**  
* **jObj** _(JObject)_  

**Returns voidvoid**  
## SetResultsList  
void **SetResultsList**_(JArray **jArr**)_  
  
[object Object]

**Parameters:**  
* **jArr** _(JArray)_  

**Returns voidvoid**  
## clone  
NewgroundsIO.objects.Response **clone**_([NewgroundsIO.objects.Response](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Response) **cloneTo**)_  
  
Clones the properties of this object to another (or new) object.

**Parameters:**  
* **cloneTo** _([NewgroundsIO.objects.Response](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Response))_\
An object to clone properties to. If null, a new instance will be created.  

**Returns [NewgroundsIO.objects.Responsevoid](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Response)**  
The object that was cloned to.  

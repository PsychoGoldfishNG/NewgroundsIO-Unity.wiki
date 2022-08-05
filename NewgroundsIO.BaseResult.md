**File:** _[\Core.cs](/PsychoGoldfishNG/NewgroundsIO-Unity/tree/main/src/NewgroundsIO/\Core.cs)_  
**Extends:** _[NewgroundsIO.BaseObject](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.BaseObject)_  
A base for every result model.  
# Public Properties  

## **component**  
**Type:** _(string)_  
The name of the component that was called to yield this result.  
## **echo**  
**Type:** _(string)_  
All components can send an echo string. They will be returned in this property.  
## **error**  
**Type:** _([NewgroundsIO.objects.Error](/PsychoGoldfishNG/NewgroundsIO-Unity/wiki/NewgroundsIO.objects.Error))_  
If there was an error with the component, this will be an Error object.  
## **success**  
**Type:** _(bool)_  
If the component was successful, this will be true. If not, you can check the error property for details.  
# Public Methods  

## BaseResult  
constructor **BaseResult**_()_  
  
Constructor

**Returns constructor**  

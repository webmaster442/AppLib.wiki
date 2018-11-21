# UnmanagedDllLoader Class
 

A class, that simplifies the dynamic loading of dll files


## Inheritance Hierarchy
<a href="http://msdn2.microsoft.com/en-us/library/e5kfa45b" target="_blank">System.Object</a><br />&nbsp;&nbsp;Webmaster442.Applib.UnmanagedDllLoader<br />
**Namespace:**&nbsp;<a href="N_Webmaster442_Applib">Webmaster442.Applib</a><br />**Assembly:**&nbsp;Webmaster442.Applib2.Common (in Webmaster442.Applib2.Common.dll) Version: 2.0.0.0 (2.0.0.0)

## Syntax

**C#**<br />
``` C#
public class UnmanagedDllLoader : IDisposable, 
	IEnumerable<string>, IEnumerable
```

The UnmanagedDllLoader type exposes the following members.


## Constructors
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_UnmanagedDllLoader__ctor">UnmanagedDllLoader</a></td><td>
Creates a new instance of UnmanagedDllLoader</td></tr></table>&nbsp;
<a href="#unmanageddllloader-class">Back to Top</a>

## Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_UnmanagedDllLoader_Dispose">Dispose()</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.</td></tr><tr><td>![Protected method](media/protmethod.gif "Protected method")</td><td><a href="M_Webmaster442_Applib_UnmanagedDllLoader_Dispose_1">Dispose(Boolean)</a></td><td>
Performs application-defined tasks associated with freeing, releasing, or resetting unmanaged resources.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_UnmanagedDllLoader_GetEnumerator">GetEnumerator</a></td><td>
Returns an enumerator that iterates through the collection.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_UnmanagedDllLoader_Load">Load(IEnumerable(String))</a></td><td>
Loads a native DLLs, The dll will only be loaded, if it hasn't been loaded yet.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_UnmanagedDllLoader_Load_1">Load(String)</a></td><td>
Loads a native DLL, if it hasn't been loaded yet.</td></tr><tr><td>![Public method](media/pubmethod.gif "Public method")</td><td><a href="M_Webmaster442_Applib_UnmanagedDllLoader_UnLoad">UnLoad</a></td><td>
Unloads a dll from the memory</td></tr></table>&nbsp;
<a href="#unmanageddllloader-class">Back to Top</a>

## Extension Methods
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Webmaster442_Applib_Extensions_IEnumerableExtensions_DistinctBy__2">DistinctBy(String, TKey)</a></td><td>
Returns all distinct elements of the given source, where "distinctness" is determined via a projection and the specified comparer for the projected type.
 (Defined by <a href="T_Webmaster442_Applib_Extensions_IEnumerableExtensions">IEnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Webmaster442_Applib_Extensions_IEnumerableExtensions_FirstIndexOf__1">FirstIndexOf(String)</a></td><td>
Finds the first index of the element, that is matched by the rule.
 (Defined by <a href="T_Webmaster442_Applib_Extensions_IEnumerableExtensions">IEnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Webmaster442_Applib_Extensions_IEnumerableExtensions_ToBindingList__1">ToBindingList(String)</a></td><td>
Converts an IEnumerable collection to a HashSet
 (Defined by <a href="T_Webmaster442_Applib_Extensions_IEnumerableExtensions">IEnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Webmaster442_Applib_Extensions_IEnumerableExtensions_ToConcurrentDictionary__3">ToConcurrentDictionary(String, TKey, TElement)</a></td><td>
Creates a System.Collections.Generic.Dictionary`2 from an System.Collections.Generic.IEnumerable`1 according to a specified key selector function.
 (Defined by <a href="T_Webmaster442_Applib_Extensions_IEnumerableExtensions">IEnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Webmaster442_Applib_Extensions_IEnumerableExtensions_ToHashSet__1">ToHashSet(String)</a></td><td>
Converts an IEnumerable collection to a HashSet
 (Defined by <a href="T_Webmaster442_Applib_Extensions_IEnumerableExtensions">IEnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Webmaster442_Applib_Extensions_IEnumerableExtensions_ToObservableCollection__1">ToObservableCollection(String)</a></td><td>
Converts an IEnumerable collection to a HashSet
 (Defined by <a href="T_Webmaster442_Applib_Extensions_IEnumerableExtensions">IEnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Webmaster442_Applib_Extensions_IEnumerableExtensions_ToQueue__1">ToQueue(String)</a></td><td>
Converts an IEnumerable collection to a Queue
 (Defined by <a href="T_Webmaster442_Applib_Extensions_IEnumerableExtensions">IEnumerableExtensions</a>.)</td></tr><tr><td>![Public Extension Method](media/pubextension.gif "Public Extension Method")</td><td><a href="M_Webmaster442_Applib_Extensions_IEnumerableExtensions_ToStack__1">ToStack(String)</a></td><td>
Converts an IEnumerable collection to a stack
 (Defined by <a href="T_Webmaster442_Applib_Extensions_IEnumerableExtensions">IEnumerableExtensions</a>.)</td></tr></table>&nbsp;
<a href="#unmanageddllloader-class">Back to Top</a>

## Explicit Interface Implementations
&nbsp;<table><tr><th></th><th>Name</th><th>Description</th></tr><tr><td>![Explicit interface implementation](media/pubinterface.gif "Explicit interface implementation")![Private method](media/privmethod.gif "Private method")</td><td><a href="M_Webmaster442_Applib_UnmanagedDllLoader_System_Collections_IEnumerable_GetEnumerator">IEnumerable.GetEnumerator</a></td><td>
Returns an enumerator that iterates through the collection.</td></tr></table>&nbsp;
<a href="#unmanageddllloader-class">Back to Top</a>

## See Also


#### Reference
<a href="N_Webmaster442_Applib">Webmaster442.Applib Namespace</a><br />
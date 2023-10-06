### Methods 

A _method_ is the same thing as a function, except it is "called on" a value. For example, if a list value were stored in `spam`, you would call the `index()` list method on that list like so: `spam.index('hello')`. The method part comes after the value, separated by a period.

> Each data type has its own set of methods. 
> * The list data type (for example), has several useful methods for finding, adding, removing and otherwise manipulating values in a list. 

### Finding a value in a List with the index() Method 

List values have an `index()` method that can be passed a value and if that value exists in the list, the index of the value is returned. If the value isn't in the list, then Python produces a `ValueError` error. 
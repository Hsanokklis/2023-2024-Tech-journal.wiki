### Methods 

A _method_ is the same thing as a function, except it is "called on" a value. For example, if a list value were stored in `spam`, you would call the `index()` list method on that list like so: `spam.index('hello')`. The method part comes after the value, separated by a period.

> Each data type has its own set of methods. 
> * The list data type (for example), has several useful methods for finding, adding, removing and otherwise manipulating values in a list. 

### Finding a value in a List with the index() Method 

List values have an `index()` method that can be passed a value and if that value exists in the list, the index of the value is returned. If the value isn't in the list, then Python produces a `ValueError` error. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/a6f98c61-6bdd-4678-90d1-ffc37a649699)

When there are duplicates of the same thing in a list the index of its appearance is returned. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/9cf59ebe-0574-465e-829e-c51dd128df73)

> The value of `Pooka` is returned as 1 and not 3, because it shows up in `index[1]` first. 

### Adding Values to Lists with the append() and insert() Methods 

To add new values to a list, use the append() and insert() methods. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/3566ffe6-793b-4053-bf9a-8280e908fea1)

> The `spam.append('moose')` method call adds the argument to the end of the list. 
> 
> Essentially adding it to the list. So now instead of 3 values in the list there are 4. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/631d7e50-464c-45bf-9fb4-4ec3d40a6392)

> The `spam.insert(1, 'chicken')` puts the `chicken` value in index one. 









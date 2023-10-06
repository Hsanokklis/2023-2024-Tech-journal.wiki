### The List Data Type 

A _list_ is a value that contain multiple values in an ordered sequence. The term _list value_ refers to the list itself not just the values inside of the list value.

> This is what a list value looks like: 
> 
> `['cat', 'bat', 'rat', 'elephant']`

* A list can be distinguished by `[]` 
* Values inside a list are called _items_ 
  - items are separated with commas 

**Example** 

Say you have the list `['cat','bat','rat','elephant']` stored in the variable `spam` 

* The code `spam[0]` would evaluate to `'cat'` and `spam[1]` would evaluate to `'bat'`

> The integer inside the brackets that follows the list is called an index. The first value in the list is at index `0`, the scond value is at index `1`, the third value is at index `2`, and so on. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/c54d0817-3831-4327-97ba-1feef5193bca)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ca5b2057-9500-44dc-95ea-9d12915b3db2)

The expression `'Hello' + spam[0]` evaluates to `'Hello' + 'cat'` 

* Python will give you an `IndexError` error message if you use an index that exceeds the number of values in your list value ie `spam[100000]` 

* Indexes can only be integer values and not floats  
  - `spam[1.0]` will not work 
  - `spam[1]` will work

* lists can contain other values and the values of the lists can be accessed using multiple indexes

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8ec20f22-d75d-4d15-b2d1-367c77de3357)

In the example above we use `spam[0][1]` to access both of the lists values 

* the first index indicates which list to use 
* the second index indicates the value within the list value 

> `spam[0][1]` will print `bat`
> * this means its choosing from the first list and then choosing the first index which is `bat`

### Negative Indexes 

Indexes start at `0`, but you can still use negative numbers for the index.

* The index `-1` refers to the last index in a list 
* The index `-2` to the second-to-last index in the list and so on 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/22d9f28a-4404-4dac-bc53-5af54a072c0f)

> if you return `spam[-1]` it will print `elephant`

### Getting Sublists with Slices 

A _slice_ can get several values from a list, in the form of a new list. 

* `spam[2]` this is an index (one integer) 
* `spam[1:4]` this is a slice (2 integers) 







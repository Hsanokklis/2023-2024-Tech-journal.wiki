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

> In a slice
> * the first integer is the index where the slice starts. 
> * The second integer is the index where the slice ends. 

A slice goes up to, but will not include the value at the second index. A slice evaluates to a new list values. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/0f930e30-2fad-4a05-ba45-24e2e2886d12)

> as a shortcut you can just leave out one or both of the indexes on either side of the colon in the slice. 
> * Leaving out the first index is the same as using `0` 
> * Leaving out the second index is the same as using the length of the list (or slicing to the end of the list)

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/062beb32-5d16-4f79-9dba-bf28fe2798e4)

### Getting a List's Length with len()  

The `len()` function will return the number of values that in a list value passed to it, just like counting the number of characters in a string value. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/97d0c87f-0346-43aa-bbad-2f7d82f9aa6b)

### Changing Values in List with Indexes 

Normally a variable name goes on the left side of an assignment statement like `spam = 42`, however you can use an index of a list to change the value at that index. 

**Example** 

`spam[1] = 'aardvark'` 

* means assigns the value at index `1` in the the list `spam` to the string `aardvark`. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/ea63f03a-037f-4f97-b21f-25ea9c353476)

### List Concatenation and List Replication

The `+` operator can combine two lists to create new list values in the same way it combines two strings into a new string value. The `*` operator can also be used with a list and an integer value to replicate the list. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/8455e5d4-349f-492b-9f1e-592eac7dbe9a)

### Removing Values from Lists with del Statements

The `del` statement will delete values at an index in a list. All of the values in the list after the deleted value will be moved up one index. 

![image](https://github.com/Hsanokklis/2023-2024-Tech-journal/assets/113212665/58a9736a-00ef-4de3-89c9-beb87edb7c82)







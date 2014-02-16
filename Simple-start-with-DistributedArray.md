DistributedArray is a container which can contain different elements. It has List-similar API and provides you to get and set elements of it in different ways. 

### Create new instance of DistributedArray.
You can do it this way: `var array = new DistributedArray<int>();`  
Now you create array which can contains int values.  

### Add some elements
You can do it with `Add` and `Insert` functions:  
`array.Add(1);  
array.Add(2);  
array.Insert(0, 0);`  
Now array containes 3 elements: 0, 1 and 3.  
Also you can use this style of code because DistributedArray implement IEnumerable<T>:  
`var array = new DistributedArray<int> {0, 1, 2};`
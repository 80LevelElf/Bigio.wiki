DistributedArray is a container which can contains different elements. It has List-similar API and provides you to get and set elements of it in different ways. 

### Create new instance of DistributedArray.
You can do it this way: `var array = new DistributedArray<int>();`  
Now you create array which can contains int values.  

### Add some elements
You can do it with `Add` and `Insert` functions.  
For example:
`array.Add(1);  
array.Add(2);  
array.Insert(0, 0);`  
Now array containes 3 elements: 0, 1 and 3.  
Also you can use this style of code because DistributedArray implement IEnumerable<T>:  
`var array = new DistributedArray<int> {0, 1, 2};`

### Remove something
As in List you can remove something use `Remove` or `RemoveAt` functions.
For example:  
`var array = new DistributedArray<int> { 0, 1, 1, 2, 3, 3 };`  
`array.Remove(1); //Remove first 1 element`  
`array.RemoveAt(array.Count - 1); // Remove last elements - unnecessary 3 element`  

### Find something
You can find something in DistributedArray using this functions: `IndexOf/LastIndexOf`, `Find/FindLast`, `FindIndex/FindLastIndex` and `FindAll`.  
For example:  
`var array = new DistributedArray<int> { 0, 1, 1, 2};`  
`array.IndexOf(1); //1`  
`array.LastIndexOf(1); // 2`  
`array.Find(item => item == 1); // return first 1 element`  
`array.FindLast(item => item == 1); // return last 1 element`  
`array.FindIndex(item => item == 1); //1`  
`array.FindLastIndex(item => item == 1); //2`  

### To get more information - read [Collections](http://msdn.microsoft.com/en-us/library/ybcx56wz.aspx)
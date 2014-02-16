### Main idea
DistributedArray is shell of collection of arrays(Blocks):    
![](http://s5.hostingkartinok.com/uploads/images/2014/02/c4d05805326e3dc8ea661bea8a05b18b.jpg)  
Each block can be empty or has elements. Size of block can't be bigger than MaxBlockSize. In default case when you create new block, it has DefaultBlockSize capacity (it can containt DefaultBlockSize elements without expanding):  
![](http://s7.hostingkartinok.com/uploads/images/2014/02/35f6f7a1ccb5bb0dd1d45fbfcdad3b22.jpg)
The main idea of this architecture - if you want to insert ot remove some element in fact DistributedArray work with only one block.  
For example we have int array(DistributedArray<int>) consist of specified blocks(start element - last element):  
`{0...1023}, {1024...2047}, {2048...3071}`  
So if you want to delete element with 100 index program do this:  
1. Find index of block which contain element with specified index.  
2. Delete element from this block.  
After all you get this array:  
`{0...1022}, {1024...2047}, {2048...3071}`  
The same hapann with block if you want to add or insert new element: program try to do it and if block will have size more than MaxBlockSize, it will be divide into 2 blocks.

### Indexig


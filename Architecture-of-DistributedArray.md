### Main idea
DistributedArray is shell of collection of arrays(Blocks):    
![](http://s5.hostingkartinok.com/uploads/images/2014/02/c4d05805326e3dc8ea661bea8a05b18b.jpg)  
Each block can be empty or has elements. Size of block can't be bigger than MaxBlockSize. In default case when you create new block, it has DefaultBlockSize capacity (it can containt DefaultBlockSize elements without expanding).  
The main idea of this architecture - if you want to insert or remove some element in fact DistributedArray work with only one block.  
For example we have int array(`DistributedArray<int>`) consist of specified blocks`{start element - last element}`:  
`{0...1023}, {1024...2047}, {2048...3071}`  
So if you want to delete element with 100 index program you should do this:  
1. Find index of block which contain element with specified index.  
2. Delete element from this block.  
After all you will get this array:  
`{0...1022}, {1024...2047}, {2048...3071}`  
The same hapanns with block if you want to add or insert new element: program try to do it and if block has size more than MaxBlockSize, it will be divided into 2 blocks.

### Indexig
The main problem of this architecture is indexing.  
For example we have 100 blocks with 100 elements and we want to get element with 1234 index. It is in the 12 block - we can calculate it easy(1234 / CountOfBlocks). But, after it we will remove this element. So now we have 99 blocks with 100 elements and one block with 99 elements. And we can't find specified index without iterating blocks. But it is too slowly for ever getting index.  
So we have 2 models of getting index at this moment:  
1. Linear search(simple iterating) for actions which can change array(for example `Insert` or `RemoveAt`)  
2. Some kind of binary search for actions which can't change array(for example `this[]`)  
Linear search is easy to understand, but how does Binary search work? 
At first we get information about all blocks: start common index and count, then we cache it in BlockStructure object. Then we try to find block which contain index with [Binary search](http://en.wikipedia.org/wiki/Binary_search_algorithm) logic.  
We calculate information about blocks only if we need to do it at this moment. For example we add 100 elements and get element with 10 index. So program cache block structure only 1 time of getting element with specified index.
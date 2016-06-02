### What is Bigio used for?

Bigio is a several collections special adapted to store a lot of elements.
Standart List<T> and LinkedList<T> is great choice for the most of cases, but they become useless if you have to work with thousands and millions of elements because of:<br />
1. Ineffective operations because of structure of List<T> and LinkedList<T><br />
2. Memory overhead of that system collections.<br />

### Getting started
There is no nuget-package of Bigio library at this moment, because it still in active development.<br />
If you want to use it you have to clone repository:<br />
Just copy-past that in git client: `git clone https://github.com/80LevelElf/Bigio.git`<br />
Then open downloaded folder, move to 'bin' folder and copy 'Bigio.dll' file to your project working directory.<br />
Then just [specify reference](https://msdn.microsoft.com/en-us/library/wkze6zky.aspx) to Bigio.dll from needed projects.

### Structure of Bigio
At this moment Bigio consist of this main parts:
1. BigArray <br />
2. BigQueue <br />
3. BigStack <br />
Click to move into separate wiki pages of each collection.

### Quck start
All Bigio collections use familiar API and interfaces to make work with it easy. <br />
API of 'BigList' quite simular to system 'List' API, for example: <br />

Insert million elements to random positions:
`var list = new BigArray<int>();`
`Random _random = new Random();`

`for (int i = 0; i < 1000000; i++)`
    `{`
       `list.Insert(_random.Next(list.Count), i);`
`}`
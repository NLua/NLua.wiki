_This page should be understood by a total noob. So only basics here. All text written in italics should be replaced by more acurate explanations._
## Download and install
_Propose development tools, e.g. Visual Studio. Propose directories etc._
## Necessary imports and other useful code lines
_What lines of code are needed in order to get all subsequent exampels work? StdOut? charset? and more ..._
## How to ...
_Links to example pages where all possible code structures in connection with NLua are covered._<br>
* Run a Lua-script stored in memory or in a file.
* Call Lua functions by name from c#.
* Publish C# functions onto a LuaState-object and call it from Lua.
* Different ways to pass data (parameters?) between C# and Lua.
* Publish a C# object onto a LuaState and access it from Lua.
* Store and call "anonymous functions" from C#.
* Publish a C# class onto a LuaState and instatiate it from Lua.
* Access global data or whole Lua tables from C#.
* Call a Lua function in one LuaState from another LuaState.
* Working with corutines.
* Working with multiple C# threads and Lua. (if allowed)
* Error handling.
* Interpreting Lua code. (if accessible in NLua)
* Debug modes during Lua compilation and execution.
* etc.
## Other commonly requestsd topics
Here I wish to list a few links related to Lua programming but not directly connected to NLua. If you find any such project or you create one yourself, I wish you would add a link to it here.
### Alter the default Lua syntax
This is probably not a project of it's own. It probably requires recompiling the Lua interpreter in C. So, it's probably more like a tutorial on how to do it. Some interpreters accepts semi colons at the end of each statement while others don't. Or you might want to allow for chinese characters in identifier names.
### Present Lua code with a cool, syntax highlighted editor
Obviously, there should be at least one GitHub project concerned with syntax highliting in C# text editors.
### Minify and/or compress Lua code
Minifying means replacing long names and consecutive blank charcaters with shorter ones and removing all comments in the process. The idea is that while the readability is close to zero, the code still runs as normal. Some programs may need to send Lua code over slow or otherwise expensive networks. Smaller code chunks are then prefered.

Code compression almost always begins with minifying, after which the compressing algorithm shrinks the text even more by converting the string to a data chunk. In order to run the code, the data chunk has to be unpacked by a corresponding reverse algorithm.

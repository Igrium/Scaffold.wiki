### The Datapack
Inside the project folder, there is a folder titled `data`. This folder contains a series of folders in the structure of a [datapack](https://minecraft.gamepedia.com/Tutorials/Creating_a_data_pack), excluding the root folder and pack.mcmeta file. Inside this folder, you can can code your datapack as you would in any other datapack.

### Dataignore
Inside the data folder there is an additional file called `dataignore.txt`. In this file, you can list files and filetypes to ignore while compiling, much like a .gitignore file. 

TODO: Elaborate on how to do this.

### Compile Scripts
Inside the data folder there is also a file titled `compile.json`. In this JSON file, you can specify Python scripts (relative to the project folder) to run before and after compiling using the string values `preCompileScript` and `postCompileScript`.

The pre-compile script will run before compilation and is passed a path to the data folder. This is useful for things like calling [scripting api](https://stevertus.com/mcscript) compile scripts. Be aware that a faulty pre-compile script can irreversibly corrupt your datapack if you're not using Source Control.

The post-compile script is called after compilation and is passed a path to the new datapack's root folder. This is useful for modifying function files that are generated automatically, or modifying the pack.mcmeta file. While a faulty post-compile script cannot corrupt your datapack, it can still cause it to not function properly.

Example compile.json:
```
{
	"preCompileScript":"scripts/pre_compile.py",
	"postCompileScript":"scripts/post_compile.py"
}
```
Every project must include a file called `gameinfo.json` in the root of it's project folder. This JSON file describes the project and it's dependencies, and is required for Scaffold to work properly.

The gameinfo.json will follow the following format:

```
{
    "title":"Project Title",
    "loadedFolders":[
        "_projectfolder_",
        "[additional folders]"
    ]
}
```

You can load additional folders by adding paths to the `loadedFolders` array. These folders will be treated as additional project folders, but project source files (like map source files) may NOT be saved in them. When handling paths, Scaffold will read `_projectfolder_`as the current project folder.

Note: According to the JSON format, Windows folder separators must be written as `\\` instead of `\`. (`/` works as well.)
Here you can see a full reference of eBuildNinja.
***
## `ex()` function
The `ex()` function is for defining executables, `.cpp` files to be compiled. 

Example: `ex("main.exe" "main.cpp")`. 

The example makes eBuildNinja check for a file on `src` folder called `main.cpp`, to compile it and save it on `target/main.exe`. And you can add a 3rd argument to this function. 

The 3rd argument is what eBuildNinja add to th `g++` compiler argument list. For example, `-static`. Full example: `ex("main.exe" "main.cpp" "-static")`.
## Comments
You can comment eBuildNinja files by putting a `#` symbol. 

Example:
`# This is a comment`
## Variabled
eBuildNinja uses some variables for adding like a project name or the project version.
Here's a list of them:
* `v.projectName(ProjectName)`
* `v.projectVersion(ProjectVersion)`

That variables should be the first thing on the `build.ninja.inf` file.

I'm looking for add more variables like `v.executablePrefix`, `v.executableSufix` or `v.targetSubfolderOutput`, but at the moment those 2 are the only ones that you can use.
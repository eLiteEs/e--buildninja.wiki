# How to implement eBuildNinja to my project
## Before we start
1. Be sure you can use `g++` command on the console.
2. Download `buildn.exe` file and put it into your project folder.
3. Your project folder should have folders `src` and `target`and a file called `build.ninja.inf`.
4. On `src` folder you have to put your C++ code, `target` folder is where the compiled .exe files are going to be.
5. On `build.ninja.inf` file you should introduce all the functions of eBuildNinja. For example put this `ex("main.exe" "main.cpp")`. This makes eBuildNinja read a file called `main.cpp` on `src` folder and output the `.exe` file to `target/main.exe`.
## Compile the project
For compiling the project you need to run the command `buildn` in where the `build.ninja.inf` file is located.
That should add on the folder `target` the executables you defined on the `build.ninja.inf` file.
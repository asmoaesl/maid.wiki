# What is Maid?
Maid is a *project manager* for C and C++ projects that make working with dependencies a breeze, and simplifies building and working with the projects created using it.

If you've ever worked with a C or C++ project without an IDE, you know what using build tools and scripts, or even compiling manually, is like. It can be a lot of trouble, especially if you're new to programming. The idea is to remove the trouble of dealing with things like build scripts or requiring an IDE.

Another generally confusing experience is using a dependency for the first time. This experience can be multiplied by not using a build tool or an IDE, and just compiling on the command line. Maid wants to make working with dependencies easy, so you can write code, not stare at red text!

# The Basics of Working With Maid
## Creating a New Project
We can create a project folder that automatically comes with a pre-configured project file and `main.c` in the `source` folder.
>I'm using Powershell for this tutorial, but this majorly applies to CMD and Bash as well.
```powershell
PS C:\Users\maid\Documents\Projects> maid new hello_maid
```
The above line created a new folder in your current directory. (I was in `C:\Users\maid\Documents\Projects`, and it created the folder at `C:\Users\maid\Documents\Projects\hello_maid`)

Now we need to navigate to the project folder to be able to run Maid commands in it:
>Non-Windows users need forward slashes "/", instead of backslashes "\\".
```powershell
PS C:\Users\maid\Documents\Projects> cd .\hello_maid\
PS C:\Users\maid\Documents\Projects\hello_maid>
```
You could also create the folder and fill it with the same files, names, and data (at least in the `Maid.toml` file), manually, and it would work the same. But why would you go through all the trouble of doing that if we can just generate it?

If you open this folder in a file browser, you'll see `Maid.toml` at the root of it, and one source file (`main.c`) in the `source/` folder. There's also an `include/` directory, but you don't need that right now. If you had a larger project, you'd make *header files*, and that's where they would go. I talk more about includes and header files in a later chapter if you're interested.

## Building and Running The Project
Here is where things get interesting! We will turn our source code into an executable program with *two short words*.
Try the following command at the root of your project:
```powershell
PS C:\Users\maid\Documents\Projects\hello_maid> maid build
```
It should generate some messages like the following if your computer is setup properly, and has [minGW](https://sourceforge.net/projects/mingw/files/) on Windows, or GCC on Linux, installed.
```
Compiling hello_maid v0.1.0 with GNU
Finished debug [unoptimized]
```
`maid build` does not run the program it builds. We have to execute it ourselves. We can do that with the following command:
### Windows
```powershell
PS C:\Users\maid\Documents\Projects\hello_maid> .\target\debug\hello_maid.exe
```
### Linux (or Bash)
```bash
$ ./target/debug/hello_maid
```
A happy program prints a happy message!
```
Hello, world!
```
And again, we could have done all of that with just *two words*, because of laziness!
```powershell
PS C:\Users\maid\Documents\Projects\hello_maid> maid run
        Compiling hello_maid v0.1.0 with GNU
         Finished debug [unoptimized]
          Running `hello_maid`
Hello, world!
```
The command above, `maid run`, builds the project and runs it for us.

## Let's Take a Look Under The Hood
We can find out what Maid is doing for us, by running the command `maid build` and passing the *flag* `--verbose`, or `-v`.
```powershell
PS C:\Users\theep\Documents\Projects\hello_maid> maid build --verbose
gcc ./source/main.c -o ./target/debug/hello_maid.exe -w -D PACKAGE_NAME="hello_maid" -D PACKAGE_VERSION="0.1.0" -D DEBUG
        Compiling hello_maid v0.1.0 with GNU
         Finished debug [unoptimized]
```
>TIP: You can see available options and flags for any subcommand by passing `--help` or `-h`. Example: `maid build -h`.

The first line of output is the whole command Maid is passing to our compiler. It contains information about our project's name, version, and even whether we're compiling in *debug* or *release* mode.

## Building With The Release Configuration
When you have a finished product, or you are about to let others run it, it's a good idea to optimize it. We can tell the compiler to optimize our code with its optimization flags and options.

Of course, since we've got Maid, we don't need to deal with compiler flags and options, because it ensures they stay the same between compilers.

We can build our program with the release configuration and optimizations with the following command:
```powershell
PS C:\Users\theep\Documents\Projects\hello_maid> maid build --release
```
It will compile our program, but as you'll see when it's finished, the output messages differ just slightly between Debug and Release configurations:
### Debug
```powershell
Finished debug [unoptimized]
```
### Release
```powershell
Finished release [optimized]
```
Optimizations remove unnecessary code and do literal hundreds of other things. It's not required, as some software is compiled without them, but it sure can help speed up the execution of a program.

If we switch on the `verbose` flag again, but now also with the `release` flag, we'll see a differing command that Maid is producing for us:
```powershell
PS C:\Users\theep\Documents\Projects\hello_maid> maid build --verbose --release
```
```
gcc ./source/main.c -o ./target/release/hello_maid.exe -O3 -w -D PACKAGE_NAME="hello_maid" -D PACKAGE_VERSION="0.1.0" -D RELEASE
```
It now includes the flag `-O3`. This is optimizations level 3, which is max.

## Switching Project Compilers
If we needed to use the Clang compiler instead of GNU, we can easily do so for our entire project.

1. Open the `Maid.toml` file of your project in your favorite text editor.
2. Add a line beneath `[build]`, and write, `preferred_compiler = "Clang"`, with the uppercase (It's important!).

Your project file should look *like* the following (notice the emphasis on "like", because Maid is always being updated):
```toml
[package]
name = "hello_maid"
version = "0.1.0"
authors = ["Johnny Appleseed"]
target = "Executable"

[build]
preferred_compiler = "Clang"
gnu_options = []
clang_options = []

[dependencies]
header_search_directories = []
linker_search_directories = []
link_libraries = []
```

Now let's try building or running the project again. You can use some of the flags we talked about earlier, and see the difference it has made.

This setting overrides user configuration and also ensures everyone compiles with the same compiler.

>For a full list of available compilers, take a look at [Supported Compilers](https://github.com/lovesanxx/maid/wiki/Supported-Compilers).

# Where To Go From Here
* Try replacing your `main.c` file with the C++ alternative. (Don't forget to change the extension, too)
* Pass the `--help` flag to Maid.
* Make a small program!
* Read some more pages from this wiki 😃
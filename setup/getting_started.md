# Compilers

## 1. What is a compiler?
It's best to think of a compiler as a translator. Computers can't understand any human language, so they need translating.
* After writing any code, you can't run it right away. You first need to **compile** it.
* Compilers are tools typically provided by massive teams of developers. These tools take the code you write, ensure it has no errors, then translate it to machine code (the computer's language).
* Later in the course, we'll get into how compilers work under the hood and what effort goes into them. For now, they can be thought of as translators for the computer.
* **Important note**: People often refer to compiling as **building**; it's the exact same thing.

## 2. Compiled vs. Interpreted Languages
While computers only understand machine code, this doesn't mean every language is compiled. This could seem confusing at first, but after writing a few programs the difference will be evident.

* Interpreted language: Rather than requiring a compiler to translate your code, interpreted languages use **interpreters**. 
* Interpreters are simply pre-written programs that can read code and appropriately do what the code requested, using their pre-existing machine instructions. In other words, it's like giving the computer a sheet of rules that it follows throughout the code.
* Rather than reading every line of code and translating it once (like compilers do), interpreters go line-by-line **every time** the program is run.
* Without all the fancy explanations, an interpreter is literally just an app that reads code and performs its pre-written instructions based on what code it sees.

### Advantages of an interpreted language:
* Setup is easier, as you only have to download the program that interprets the code.
* Prototyping is typically quicker because you can run the code right away.

### Advantages of a compiled language:
* Because the code is read all at once and translated directly to machine code, it runs significantly faster than code written by interpreted languages.
* Errors are usually caught before the program gets a chance to run; interpreted languages can sometimes fail to notice them until it's too late. This causes the program to crash easily.
* Compiled programs usually take up less memory than interpreters running code, as interpreters must store extra information to function properly.

## 3. Installing a compiler
Each platform has different compilers, and choosing the right one is necessary.

### On windows:
* **Recommended (MinGW-w64 via WinLibs):** Keeps your setup aligned with the rest of this tutorial so the same build commands work smoothly alongside macOS and Linux. **Recommended website**: https://winlibs.com 
* Choose a version (one of the newer versions), download it, then extract the zip folder somewhere permanent without spaces or temporary cleanup (such as `C:\mingw64` or `C:\tools\mingw64`). Avoid `Downloads` or `Desktop`.
* Navigate to the extracted folder, then click into the `bin` folder. At the top, copy the path to this folder.
* Next, you need to allow your computer to find your compiler from whatever folder you end up working from. This is done by adding the compiler to the `PATH`.
* Go to the windows search bar, and open `Edit the system environment variables`. Select `Path` -> `Edit` -> `New`, and add the full path to your bin folder (paste the path you copied earlier).
* Click `OK` on all dialogs to save.

* **Testing**: Close any already-open Command Prompt, PowerShell, or editor terminals so they pick up the updated `PATH`. Open `terminal` using the windows search bar, and run `g++ --version`. If your compiler was successfully added to the `PATH`, it will find the compiler and tell you its version.

* **Common Pitfalls**: If g++ couldn't be found, there are a few possible reasons.
    * Old terminals don't see `PATH` changes: If you ran this test on a terminal that's been open since before the path was added, it will fail to see this path. Just open a new terminal and try again.
    * Double check the path you added points to the `bin` folder inside of your `mingw64` folder. Without a path to `bin`, your computer can't find your compiler and run it.
    * *Note*: If you ever move the location of your compiler, you must also update the `PATH` to point to the new location.

### On Mac:
* **Recommended (Xcode Command Line Tools):** Gives you Apple's `clang++` compiler and standard command-line build tools without downloading the full Xcode app.
* Open **Terminal**, run `xcode-select --install`, and follow the prompt to finish installation.
* **Testing:** Open a fresh **Terminal** window and run `clang++ --version` (or `g++ --version`) to verify the compiler is available.
* **Common Pitfalls:**
  * *The `g++` alias:* On macOS, running `g++` actually runs Apple's `clang++` compiler rather than GNU `g++`. Keep that in mind if a flag or warning behaves slightly differently from Linux or WinLibs.
  * *Command-line tools vs. full Xcode:* If `xcode-select --install` says tools are already installed or throws an error, check that the active developer directory is set properly with `xcode-select -p` (usually `/Library/Developer/CommandLineTools`).

### On Linux:
* **Recommended (`g++` or `clang++`):** Install your distribution's C++ compiler and build utilities via your package manager so `g++` (or `clang++`) and standard headers are available in your `PATH`.
  * *Debian / Ubuntu:* `sudo apt update && sudo apt install build-essential`
  * *Fedora:* `sudo dnf install gcc-c++`
  * *Arch Linux:* `sudo pacman -S base-devel`
* **Testing:** Open a terminal and run `g++ --version` to confirm the compiler is installed and in your `PATH`.
* **Common Pitfalls:**
  * *Missing C++ compiler package:* On some distros, installing `gcc` alone only installs the C compiler; make sure `g++` (`gcc-c++` / `build-essential`) is installed.
  * *Outdated default compiler:* Older LTS distros can ship an older default `g++`; if you hit missing C++20/C++23 features later in the tutorial, you may need a newer GCC or Clang package from your distro or toolchain repo.

## 4. Installing an IDE

### What is an IDE?
* An IDE is an app you'll use to write code. They typically have good color-coding, formatting, and useful keyboard shortcuts to write code quicker.
* They also come with community-made extensions that can improve debugging and give you a smoother experience.
* The IDE that we'll use in this tutorial is Microsoft's **Visual Studio Code**, but you can always use your own and follow along.

### Installing VS Code:
* Search for **Visual Studio Code download** (or go to `code.visualstudio.com`), download the installer for your operating system, and run it with the default settings.
* Once installed, open VS Code, open the **Extensions** view (`Ctrl+Shift+X` on Windows/Linux or `Cmd+Shift+X` on Mac), and install the official **C/C++** extension (`ms-vscode.cpptools`). This extension allows our new IDE to recognize code written in C/C++.

## 5. Your First Build & Run
*Note*: These instructions assume vscode is the IDE of choice.
* First, we need to create a directory to keep our code organized. 
* **Recommended structure**: Using your file navigator (Finder on Mac, Files on Windows, or the Linux file navigator), create a new folder in your chosen location called `cpp-deep-dive`, then inside that folder create another folder called `Lesson 1`. Each lesson, we'll create a new folder in `cpp-deep-dive`.
* Next, we need to set up a **build command**.
* Compilers come with lots of commands and arguments we can pass through to make them detect stuff, act differently, and optimize aggressively. For now, we can practice setting a c++ standard.
* This tutorial will cover `C++20` concepts, so we need to indicate that we require the compiler to recognize features from this version and below.
    * *Note*: Every 3 years, the C++ community comes up with a new version, containing new features. The number represents the date the version was released. This means we have c++11, c++14, c++17, c++20, etc. up to the newer c++26. c++20 is widely supported and a great starting point.
    * A worry I had when I started out was that new versions were like different languages, where code that runs in one version wouldn't run in newer ones. **This is not the case**. New versions typically just introduce new features.
* In vscode, click `open folder`, navigate to `Lesson 1`, and hit `open`. In the top left of vscode, you should now see `Lesson 1`. to the right of it, you'll notice three buttons. The first two are `New File` and `New Folder`. Click on `New File`, and call it `main.cpp`.
* Click on `main.cpp` if you're not already in it, click on your new file and you should now see a place to type.
* Paste in the below code:
```cpp
#include <iostream>

int main(){
    std::cout << "Hello, World!" << std::endl;
    return 0;
}
```
* Next, save your file using `ctrl + s` (Windows/Linux) or `cmd + s` (Mac), then direct your attention to the top section of vscode. Click `Terminal`, then `Configure default build task`. 
* Next, click your chosen compiler. This typically looks like `C/C++: clang++ build active file` or `C/C++: g++ build active file`. 
* Upon clicking your compiler of choice, vscode will create a new folder called `.vscode`, which contains `tasks.json`. This provides a convenient way to compile your program, as it gives default build instructions. 
* Inside the `"args"` section, you'll see quoted arguments starting with a `"-"`. These are known as **build flags**, and they customize the behavior of your compiler.
* These build flags provide something important to this tutorial: Specifying c++ version.
* Add a new flag anywhere in the list (make sure it follows the pattern of having a comma at the end if there are flags after it): `"-std=c++20"`
* The flag we just added tells the compiler that we are compiling with C++20, which will be important later on.
---
* Now there's only one more thing to do: Compile and run your program.
* While `main.cpp` is selected, hit `ctrl + shift + b` (Windows / Linux) or `cmd + shift + b` (Mac).
* Example terminal of a successful build:
```
 *  Executing task: C/C++: clang++ build active file 

Starting build...
/usr/bin/clang++ -fcolor-diagnostics -fansi-escape-codes -g '/Users/sprch28/Desktop/cpp-deep-dive/Lesson 1/main.cpp' -o '/Users/sprch28/Desktop/cpp-deep-dive/Lesson 1/main'

Build finished successfully.
 *  Terminal will be reused by tasks, press any key to close it. 

```
* Close this build terminal, then hit `ctrl + shift + ~` to open a new terminal.
* To run your program, type `./main` into your new terminal, and you should see your program execute!
```
sprch28@MacBook-Pro Lesson 1 % ./main
Hello, World!
```
* *Note to Windows users*: The program your compiler created is usually called `main.exe`, not just `main`. Try running `./main.exe` or `.\main.exe` if `./main` doesn't work.

## 6. Common Beginner Errors
There are many reasons why the compiler may yell at you and fail to create a final application, but here are the commonly encountered reasons for beginners:
* Missing semicolon: In c++, a semicolon acts like the end of a statement, similar to a period in human languages. Missing semicolons can sometimes produce very vague errors, so always double check they're in all the required places.
    * While some programming languages rely on indentation to explain where things start and end, c++ does not. This is why semicolons are required.
* Running before building: If you try to run `./main` before building, `main` or `main.exe` doesn't even exist yet. This will mean your computer can't find it and you need to compile. This is also a consideration to have when re-compiling. If you had a bug but fixed it and forgot to build again, running the program will mean you're running the old program with the bug.

## 7. Common Programming Vocabulary

* **Syntax:** The grammar, spelling, and punctuation rules of a programming language. Just like English has rules about periods, commas, and word order, C++ requires specific symbols (such as semicolons `;` at the end of statements and curly braces `{}` around blocks of code) in the right places. Breaking syntax rules causes a **syntax error**, stopping the compiler from building your program until fixed. *(Note: Valid syntax only means the compiler can read your code; it does not guarantee your program does what you intended.)*
* **Source code:** The human-readable text you write in files like `main.cpp` before a compiler turns it into something the computer can run.
* **Executable (or Binary):** The compiled program file (such as `main` on Mac/Linux or `main.exe` on Windows) that your operating system can actually run.
* **Build & Build Flag:** **Building** is the full process of compiling (and linking) your code into an executable; a **build flag** (such as `-std=c++20`) is an extra option passed to the compiler to change how it behaves.
* **Header file & Standard Library:** Header files (such as `<iostream>`) declare tools so your code knows they exist, bringing in functionality from the **C++ Standard Library** (this will make sense in future lessons).
* **Variable & Data Type:** A **variable** is a named spot in memory that stores data, and its **data type** tells C++ what kind of value it holds and how much space it needs.
* **Compiler Error vs. Bug:** A **compiler error** stops your program from building due to invalid syntax or missing declarations; a **bug** (or logic/runtime error) happens when the program builds or runs, but behaves unexpectedly or crashes.
* **IDE vs. Text Editor:** A **text editor** lets you edit code files cleanly, while an **IDE** (or an editor like VS Code paired with extensions) adds features such as debugging, error hints, and build integration.

---
### Final Considerations
* Notice that when creating a default build task in our example, it was labeled as `build active file`. This is because whatever cpp file you have open while building, the compiler will create the program with the same name as it. If you have `hello.cpp` and build that file, the build task vscode generated will compile the code to `hello` or `hello.exe`, so you need to run `./hello`  or `./hello.exe` instead of `./main` / `./main.exe`

# Menu
- [General](https://github.com/tmp64/BugfixedHL/wiki/Building-guide#general)
  - [CMake settings](https://github.com/tmp64/BugfixedHL/wiki/Building-guide#cmake-settings)
- [Build instructions](https://github.com/tmp64/BugfixedHL/wiki/Building-guide#build-instructions)
  - [Windows](https://github.com/tmp64/BugfixedHL/wiki/Building-guide#windows)
  - [Linux](https://github.com/tmp64/BugfixedHL/wiki/Building-guide#linux)
  - [macOS (not supported)](https://github.com/tmp64/BugfixedHL/wiki/Building-guide#macos)
- [Automatic deployment](https://github.com/tmp64/BugfixedHL/wiki/Building-guide#automatic-deployment)
- [Build scripts](https://github.com/tmp64/BugfixedHL/wiki/Building-guide#build-scripts)

# General
BugfixedHL uses CMake to generate build files for various platforms and IDEs.<br>
The repository needs to be cloned *recursively* to fetch all submodules. GitHub's "Download ZIP" will not work correctly.

## CMake settings
- `USE_VGUI2` - configures whether or not VGUI2 and its UI elements should be enabled
- `AUTO_DEPLOY` - whether or not built files should be copied to deployment paths. TODO

# Build instructions
## Windows
### Requirements
- Windows 7 or newer
- Visual Studio 2015 or newer
- Git for Windows
- CMake

### Steps
1. Clone the repository using Git<br>
   `git clone --recursively https://github.com/tmp64/BugfixedHL.git`
2. Use CMake to generate build files for Visual Studio.<br>
   If you wish to use other IDE (e.g. Qt Creator or Visual Studio Code), you will have to build with MSVC++ compiler. GCC/MinGW/MSYS and others are not supported on Windows.
   - Use CMake GUI
     1. Set the source code location to \<repo root\>.
     2. Set the build directory to \<repo root\>/build<br>
        *build\* directories are added to .gitignore.*
     3. Press "Configure" and set your Visual Studio version.
     4. Change settings however you like.
     5. Press "Configure" and "Generate".
   - Use CMake CLI
     ```cmd
     cd BugfixedHL
     mkdir build
     cd build
     cmake -DUSE_VGUI2=1 -DAUTO_DEPLOY=1 ..
     ```
3. Open <repo root>/build/BugfixedHL.sln in Visual Studio and you're done.

## Linux
### Requirements
- Git
- CMake
- C++14 compiler. Tested with GCC 7, Clang should work too.
- `make`
- `pathcelf` (see scripts/FixClientLibPath.sh for details)

### Steps
1. Clone the repository using Git<br>
   `git clone --recursively https://github.com/tmp64/BugfixedHL.git`
2. If your IDE supports CMake, use it. Otherwise, generate Makefiles using CMake.
   ```bash
   cd BugfixedHL
   mkdir build
   cd build
   cmake -DUSE_VGUI2=1 -DAUTO_DEPLOY=1 ..
   ```
3. Now you can use `make` in build directory to build the libraries.

## macOS
macOS is not supported at the moment. You're on your own.

# Automatic deployment
BugfixedHL provides a way to automatically copy built libraries to necessary locations during development.<br>
This is done by enabling `AUTO_DEPLOY` in CMake, creating PublishPath<something>.txt in \<repo root\>/scripts and filling it with paths where files should be copied to, one path per line.

### Client library
- File name: PublishPathClient.txt
- Contents: path to cl_dlls folder
- Example: `D:\Projects\HalfLife\HL1_Debugging\Client1\valve\cl_dlls`
- Files to be copied:
  - client.dll/client.so
  - client.pdb (Windows only)

### Server library
- File name: PublishPathServer.txt
- Contents: path to dlls folder
- Example: `D:\Projects\HalfLife\HL1_Debugging\Server1\valve\dlls`
- Files to be copied:
  - hl.dll/hl.so
  - hl.pdb (Windows only)

### AMXX module
- File name: PublishPathAMXXModules.txt
- Contents: path to AMX Mod X modules folder
- Example: `D:\Projects\HalfLife\HL1_Debugging\Server1\valve\addons\amxmodx\modules`
- Files to be copied:
  - bugfixedapi_amxx.dll/bugfixedapi_amxx_i386.so
  - bugfixedapi_amxx.pdb (Windows only)

# Build scripts
There are some special build scripts that create release archives. All of them are named Make<something>Release.bat (Windows) or Make<something>Release.sh (Linux), create *build_auto_<something>* build directory, don't deploy and are required to be executed from <repo root>:
```bash
cd <repo_root>
./scripts/MakeClientRelease.sh
```

## Windows
Requirements:
- Git
- Visual Studio
- CMake
- 7-Zip

Limitations:
- Visual Studio and 7-Zip paths are hardcoded.

## Linux
Requirements:
- Git
- CMake
- `make`
- `pathcelf` (see scripts/FixClientLibPath.sh for details)

Limitations:
- Works too perfectly :)
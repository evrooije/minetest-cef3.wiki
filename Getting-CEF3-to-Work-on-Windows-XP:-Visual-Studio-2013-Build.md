### Prerequisites

* NuGet
* Git
* Visual Studio 2013/ Visual Studio Express 2013
* CMake and CMake GUI
* Windows versions of the dependent DLLs

### The Issue
The latest version of CEF3 supporting Windows XP is the 2623 branch. Unfortunately there no longer is a binary build available of this version as the cefbuilds.com site is no longer available and the Spotify provided builds do not go all the way back to the versions that support XP. At this moment the Minetest-CEF3 project does not provide its own browser client and depends on the cefclient.exe which can only be built easily using the CEF binary package. Building such a browser is not trivial and will take quite some time to complete. The alternative (completely building libcef from source) is a major pain, depends on the Chrome sources and can easily take a whole day to compile.

### The Quick and Dirty Solution
CEF3 consists of various elements which are all available online. Finding the right combination of these elements and adjusting some of them in the right way will allow for an older version of the cefclient.exe to be "easily" built and linked against the older static libcef_wrapper library (linked against the older libcef runtime). These elements are:

* The CEF3 2623 runtime distributable (libcef.dll): This is available as part of the CefSharp project as a NuGet package
* The CEF3 2623 SDK (libcef_dll_wrapper.lib and header files): This is available as part of the CefSharp project as a NuGet package
* The CEF3 2623 sources from which we can extract the cefclient source code: Available on the CEF3 Bitbucket
* The latest CEF3 binary package from which we can extract working CMakeFiles: Available on the CEF3 Bitbucket. We need those as the ones from the libcef source distribution build way more than we need. In addition, the libcef_dll_wrapper and cefclient CMakeFiles are not fit for purpose and need to be generated as part of the libcef build

The approach is to NuGet the ditributable and SDK, Git clone/ checkout the 2623 branch, secure the cefclient source from that branch, download and extract the binary package, in the binary package completely replace the tests/cefclient with the older cefclient source and then hack the binary package's CMakeFile to use the older 2623 sources.

### Getting the CEF3 2623 Sources and DLLs

`NuGet Install cef.redist.x86 -Version 3.2623.1396`

OR (for 64 bit)

`NuGet Install cef.redist.x64 -Version 3.2623.1396`

SDK package:

`NuGet Install cef.sdk -Version 3.2623.1396`

Old sources to get the cefclient from:

`git clone -b 2623 https://bitbucket.org/chromiumembedded/cef/git`

Download a binary for the correct platform (Windows 32 or 64 bit) from http://opensource.spotify.com/cefbuilds/index.html and extract. We will meddle with this binary.

We will refer to the directory where you have extracted the binary as <cef_binary>. Where you have installed the SDK directory is <cef_sdk>, runtime (redistributable) is referred to as <cef_runtime>. The directory with the old sources is <cef_2623_src>.

### Replace cefclient and Modify CMakeLists
* Run CMake GUI on the <cef_binary> and configure the project (but do not generate yet!). This will generate the CMakeLists.txt make files
* Copy/ safeguard <cef_binary>/tests/cefclient/CMakeLists.txt somewhere for later retrieval
* Copy/ safeguard <cef_binary>/tests/cefclient/resources/win/compatibility.manifest somewhere for later retrieval
* Remove <cef_binary>/tests/cefclient
* Copy the <cef_2623_src>/tests/cefclient directory to <cef_binary>/tests
* Copy the backed up cefclient CMakeLists.txt back to <cef_binary>/tests/cefclient. Now we have a make file again, but obviously it is completely wrong as for the latest version. It should be modified to target the older sources ...
* Copy the backed up compatibility.manifest back to <cef_binary>/tests/cefclient/resources/win.
* Modify <cef_binary>/tests/cefclient/CMakeLists.txt and replace all the source files with the ones from the new cefclient one

One important thing to note here is that the 2623 branch cefclient is much more simple and self contained and at that time actually did not depend on the other directories under <cef_binary>/tests. Remove any of those references to the other directories. So e.g. anything that is referring to ../shared can be safely removed from the CMake file. Also, make sure you properly reference the correct sources for the correct platform. E.g. if you specify the Windows sources, make sure to remove the _gtk or _mac source and header files. This bit is tedious, but necessary to ensure the right sources are included in the resulting project or risk CMake to fail on missing source files ... In any case, you want to have the correct sources in order to regenerate the solution from CMake.

Alternatively, the sources could all be removed and manually added to the project in Visual Studio of course, but you will have an issue when you have to regenerate from CMake and you will have to make sure you include the correct sources (again, include things that say _win or _std, but exclude _gtk, x11 or _mac etc.).

If at this point you are starting to get clueless, reconsider if you should be doing this in the first place ...

Close CMake, remove CMakeCache.txt, open CMake, make sure the directories are set correctly still. At this point you might already want to try and change any compiler/ linker options, but for some reason when I did this, it had no effect and I still had to manually change some options in Visual Studio itself. When ready, hit configure, configure again, solve issues and when all is done and configuring correctly, hit configure again and then generate to generate the VS2013 solution.

DO THE FOLLOWING FOR BOTH Release AND Debug! Open the solution. Now make sure the platform toolset is changed to v120_xp (should work out of the box on WinXP SP3). I have not tried v100 or v90 so I don't know whether that would work, but v120_xp should be sufficient. So open the cefclient project property pages and change toolset to v120_xp. If you do not know what I am talking about or how to do this, Google it. But maybe then again this might not be for you ...

Then double check the following as well for both Release and Debug:

* Add <cef_sdk>/CEF;<cef_binary>/tests;<cef_binary> to the include directories, IN THIS ORDER. If the incorrect order is used, the <cef_binary>/include is used, which contains unprocessed headers. Yes I know, stupid Google build system that modifies header files as part of the build -_-
* Double check that Standard Windows Libraries are used (so no MFC), Unicode as character set and no CLR support
* The project must be set to Multi-threaded DLL (MD) under code generation
* Make sure <cef_sdk>/CEF;<cef_binary>/tests;<cef_binary> are added to the include directories under resources as well, or some .rc files might not compile due to headers not being found

This part will deviate between Release and Debug!

Update the linker input properties and make sure you alter libcef.lib and libcef_dll_wrapper.lib to refer to the version 2623 libraries (obviously replacing <cef_sdk> with the actual directory where the SDK is installed).

For the Release configuration (when targeting x86):

<cef_sdk>\CEF\win32\release\libcef.lib  
<cef_sdk>\CEF\win32\release\VS2013\libcef_dll_wrapper.lib

For the Debug configuration (when targeting x86):

<cef_sdk>\CEF\win32\debug\libcef.lib  
<cef_sdk>\CEF\win32\debug\VS2013\libcef_dll_wrapper.lib

For the Release configuration (when targeting x64):

<cef_sdk>\CEF\x64\release\libcef.lib  
<cef_sdk>\CEF\x64\release\VS2013\libcef_dll_wrapper.lib

For the Debug configuration (when targeting x64):

<cef_sdk>\CEF\x64\debug\libcef.lib  
<cef_sdk>\CEF\x64\debug\VS2013\libcef_dll_wrapper.lib

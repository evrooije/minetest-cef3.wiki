### Prerequisites

* Windows 7 or higher (physical or virtual machine) to run VS2013
* Windows XP (physical or virtual machine) to test the end product
* NuGet
* Git
* Visual Studio 2013/ Visual Studio Express 2013
* CMake and CMake GUI
* Windows versions of the dependent DLLs
* (Optional: Visual Studio 2010/ Visual Studio Express 2010 or the v100/ v90 platform kits installed on the VS2013 box, in order to target older platforms from within VS2013. NOTE: I have NOT tested this, so you are on your own)

### The Issue
The latest version of CEF3 supporting Windows XP is the 2623 branch. Unfortunately there is no longer a binary build available of this version as the cefbuilds.com site is not online anymore it seems, and the Spotify provided builds do not go all the way back to the versions that support XP. At this moment the Minetest-CEF3 project does not provide its own browser client and depends on the cefclient.exe which can only be built easily using the CEF binary package. Building such a browser is not trivial and will take quite some time to complete. The alternative (completely building libcef from source) is a major pain, depends on the Chrome sources and can easily take a whole day to compile.

Another issue is the minimum requirement of CEF to be built with Visual Studio 2013+. Even though VS2013 can target Windows XP, it can only run on Windows 7. So there is no option to compile CEF3 on Windows XP using VS2010, nor is there the possibility to run VS2013 on Windows XP.

### The "Quick" and Dirty Solution
First of all, make sure you have Visual Studio (Express) 2013 installed on a minimum Windows 7 box. Have a separate Windows XP box available for testing. For this you may want to run a virtual machine on your main box.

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

Close CMake, remove CMakeCache.txt, open CMake, make sure the directories are set correctly still. At this point you could already try and change any compiler/ linker options to avoid having to manually set them every time the solution is generated. When ready, hit configure, configure again, solve issues and when all is done and configuring correctly, hit configure again and then generate to generate the VS2013 solution. I had to rush getting this to work, but may update the CMakeLists.txt myself to set the correct options via the make file.

### Open the Visual Studio Solution and Make Necessary Changes
Open the solution and modify the cefclient project references in order to decouple the cefclient project from the other projects in the solution (this could have been done in the CMakeLists.txt but at the time I really did not want to bother doing so). So, under common properties, remove all references except ZERO_CHECK. This will unlock the project dependencies. Apply the changes and close the properties. Right click on the cefclient project, then open Build Dependencies->Project Dependencies. In here, make sure everything is unchecked except ZERO_CHECK.

Open the cefclient project properties again and DO THE FOLLOWING FOR BOTH Release AND Debug! Make sure the platform toolset is changed to v120_xp (should work out of the box on WinXP SP3). I have not tried v100 or v90 so I don't know whether that would work, but v120_xp should be sufficient. So open the cefclient project property pages and change toolset to v120_xp. If you do not know what I am talking about or how to do this, Google it. But maybe then again this might not be for you ...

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

At this stage, all should be good to go (I hope I did not miss or forget anything ...........) So time to build.

### Start the Build and Manually Copy CEF3 Dependencies
Do not do a full build of the solution, as that really makes no sense (e.g. why build the libcef_dll_wrapper if we already have one). We can safely do a build of the cefclient project only. As we removed the build dependency on the other projects, those will not be built and potentially cause problems. Solve any remaining issues e.g. things I forgot to mention in the previous steps.

If all goes well, you will find the build result in <cef_binary>/tests/cefclient/Release or <cef_binary>/tests/cefclient/Debug depending on the config used to build the project! But we are _STILL_ not done yet, as we need to copy a bunch of stuff to the Release/ Debug directories still. Copy the following files to both the Release and Debug directories:

When targeting x86:

All files (all the DLLs and the two .bin binary blob files) under <cef_runtime>/CEF/x86 must be copied to <cef_binary>/tests/cefclient/Release and <cef_binary>/tests/cefclient/Debug

When targeting x64:

All files (all the DLLs and the two .bin binary blob files) under <cef_runtime>/CEF/x64 must be copied to <cef_binary>/tests/cefclient/Release and <cef_binary>/tests/cefclient/Debug

For both x86 and x64:

Copy the icudtl.dat file to Release and Debug!!!!! If this file is not there, CEF3 will not work!  
All the pak files under <cef_runtime>/CEF must be copied to the Release and Debug directories  
Copy the locales directory, so there should be a Release/locales and Debug/locales

### Run cefclient.exe

The moment of truth. Double click cefclient.exe and see if it works or if it crashes and burns. If all went well it should open a Window and open Google. If there are any issues you can check the debug.log file to try and determine the cause.

The real moment of truth however is to see if it works on Windows XP. Copy the entire <cef_binary>/tests/ceflcient/Release or <cef_binary>/tests/cefclient/Debug to the Windows XP (virtual) machine. On the XP box, start cefclient.exe and pray that it starts.

### Troubleshooting

A couple of things could go wrong:

* It says it is not a valid Windows application: Make sure the target platform is v120_xp and NOT v120, and make sure the correct DLLs are used. E.g. ensure that you are not using the DLLs provided by the binary package as they might not work on XP, but rather use the ones provided by the CEF3.2623 redistributable that you downloaded with NuGet
* It can't open specific DLLs: Make sure you have the right copied, e.g. 64 bit DLLs for a 64 bit cefclient build, and again, make sure you are not using the DLLs provided by the binary package
* It crashes: Check the debug.log. A common mistake is to forget to copy the icudtl.dat file to the same directory where the cefclient is installed. Other causes could again be issues with wrong DLLs, so make sure those are all correct as per the above points

### Next Steps

You know have all the components needed to integrate CEF3 in Minetest. Fire up CMake GUI on minetest-cef3, supply the libcef.lib and libcef_dll_wrapper.lib files provided in <cef_sdk> as the CEF3 shared and wrapper library in CMake, provide <cef_sdk> as the CEF3 include and setup all the other stuff and dependencies needed for Minetest. Make sure Minetest is built as MD (multi-threading dynamic) and NOT MT (multi-threading static) as that will result in a conflict of library types to be linked, which will fail. You can set that up in the CMake configuration under advanced options, or you can modify the project in VS2013 (but make sure you update all projects in the solution).

Configure and generate the make files for VS2013, open the solution and change the target platform again to be v120_xp in order to build Minetest for Windows XP. If all is well, it should build, but you may need to tweak things here and there (check include directories, target platform, runtime library to be used, linker options, etc.).

Once you have your minetest.exe, copy the entire contents of the cefclient (Release or Debug) into the same directory as minetest.exe!!! Meaning, all things like libcef.dll, icudtl.dat, the pak files, locales directory, the .bin blobs, all the other DLLs, etc. etc. Start Minetest and create the browser test game, place a browser block, punch it and hope that it does not crash. In case of issues, check the debug.txt file (note! called txt in this case).

### Some Final Words

This is a lot of trouble to get this to work. It took me almost 2 weeks and 10 tries to figure this out. So if you have to venture into this, I wish you good luck trooper! Oh, and you are on your own, as I will NOT support any of the above whatsoever or answer any questions about this, nor will the chromiumembedded team as this approach is completely unsupported by them.
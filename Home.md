So ... What is this all about? This is to get Minetest to work with an embedded in-game browser. The Wiki pages will help you understand the MT CEF3 API, how to build and various notes on how I got or am getting things to work. For now, on this page, a quick start for Linux:

First [download a standard distribution of the Chromium Embedded Framework binary from Spotify](http://opensource.spotify.com/cefbuilds/index.html). Extract it somewhere, e.g. for the sake of this example in your home directory. The version/ commit level of CEF3 I am using at the time of this writing is e.g. [cef_binary_3.2987.1591.gd3e47f5](http://opensource.spotify.com/cefbuilds/cef_binary_3.2987.1591.gd3e47f5_linux64.tar.bz2). After downloading, generate the makefiles and run make. E.g.:

```
wget http://opensource.spotify.com/cefbuilds/cef_binary_3.2987.1591.gd3e47f5_linux64.tar.bz2
tar xf cef_binary_3.2987.1591.gd3e47f5_linux64.tar.bz2
cd ~/cef_binary_3.2987.1591.gd3e47f5_linux64
cmake -G "Unix Makefiles"
make
```

Resolve any missing dependencies you may have (I will look into the exact requirements later, as I downloaded the ones I needed already an not sure anymore which ones they are) until you have the below files in the cef_binary_3.2840.1513.gf7effc7_linux64/cefclient/Release directory. They will need to be copied to the Minetest bin folder later. It is vital that this is done, especially for the blobs and the ICU data as without them, CEF3 won't work.

```
yourname@yourhost:~/cef_binary_3.2840.1513.gf7effc7_linux64/cefclient/Release$ ls
cef_100_percent.pak  chrome-sandbox          locales
cef_200_percent.pak  devtools_resources.pak  natives_blob.bin
cefclient            files                   snapshot_blob.bin
cef_extensions.pak   icudtl.dat
cef.pak              libcef.so

```

Next step is to clone this repository and (as per building Minetest) from the top level directory execute (note the CEF3_PREFIX):

```
cd ~
git clone https://github.com/evrooije/minetest-cef3
cd ~/minetest-cef3
cmake . -DENABLE_GETTEXT=1 -DENABLE_FREETYPE=1 -DENABLE_LEVELDB=1 -DENABLE_REDIS=1 \
-DBUILD_CLIENT=1 -DBUILD_SERVER=1 -DCMAKE_BUILD_TYPE=Debug -DRUN_IN_PLACE=1 \
-DENABLE_SPATIAL=1 -DENABLE_SOUND=1 -DENABLE_LUAJIT=0 -DENABLE_SYSTEM_GMP=1 \
-DENABLE_SYSTEM_JSONCPP=1 -DVERSION_EXTRA=Beerholder-dev \
-DCEF3_PREFIX=/home/yourname/cef_binary_3.2987.1591.gd3e47f5_linux64
make
```

Replace /home/yourname/cef_binary_3.2987.1591.gd3e47f5_linux64 with where ever you extracted the CEF3 binary. The CMake will try to find the libraries and add the CEF3 includes. Change the other options to your liking. Once the build is completed, you will need to copy the CEF3 library, cefclient and the other files like the blobs and the ICU data to the Minetest bin directory. Luckily the CEF3 build puts all the required files together in the cefclient/Release directory so all you need to do is:

```
cd ~/cef_binary_3.2840.1513.gf7effc7_linux64/cefclient/Release
cp -R * ~/minetest-cef3/bin
cd ~/minetest-cef3/bin
./minetest
```

Create a new single player game and choose the Browser Test game, or if you want, copy the browser mod in games/browser_test/mods/browser to any other game where you would like to test the browser functionality e.g. in minetest_game if you like and start that game. At the time of writing, [MOD] Browser [browser] only supports a new FormSpec element called, how original, "browser". It sets the FormSpec size, the browser size and URL to display when punching the node. In the game, do:

```
/grant singleplayer all
/give singleplayer browser:browser
```

Place the block, punch the block and enjoy!
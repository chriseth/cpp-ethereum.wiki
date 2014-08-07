Please use this page to specify any hints on the compatibility of the Ethereum software base and how you got it to build or what you did while attempting.

## Ubuntu

### 12.04
Pretty problematic building/installation, with plenty of issues. Highly recommended to upgrade to the 14.04 (which is also a LTS version). 
#### TROUBLESHOOTING

##### Basic references & requirements
Here there is a step-by-step guide (although it gives some problems, it's the best available):
http://askubuntu.com/questions/414293/how-to-install-ethereum

And here a thread of common problems found with 12.04:
http://forum.ethereum.org/discussion/203/how-to-install-ethereum-on-ubuntu-12-04

Requirements: you will need gcc-4.7, g++-4.7, libboost1.53-all-dev (apart from libboost1.53-dev), qtbase5-dev. You need PPA repositories for all of them, e.g.:
```
sudo apt-add-repository ppa:ubuntu-sdk-team/ppa
sudo apt-add-repository ppa:apokluda/boost1.53
sudo apt-get update
```

For gcc, the linked http://www.swiftsoftwaregroup.com/upgrade-gcc-4-7-ubuntu-12-04/ is useful but you still may find issues. There is plenty of info googling < ubuntu 12.04 gcc 4.7 >. Note the following troubleshooting on gcc. 

#### Version conflict with libminiupnpc8 / libminiupnpc-dev
That's a library that has a version conflict (1.6-3ubuntu1 and 1.6-precise2), probably related to previous Bitcoin-related software in the same Ubuntu. `sudo aptitude install libminiupnpc-dev` should help solving it. Otherwise, `apt-cache policy libminiupnpc8` will show the different versions it has available in the repositories. You can either use repository pinning (to change priorities) or remove repositories to force apt-get to install the desired version. Some related info in: http://forum.ethereum.org/discussion/203/how-to-install-ethereum-on-ubuntu-12-04

#### "CMake Error at CMakeLists.txt:104 (message): ethereum requires g++ 4.7 or greater" error
While executing `cmake ../cpp-ethereum -DCMAKE_BUILD_TYPE=Release`, such error may appear even if you installed gcc-4.7 and g++-4.7. You can check the default version by `g++ --version`. You may be able to fix it using update-alternatives. Following http://askubuntu.com/questions/26498/choose-gcc-and-g-version you may do:
Remove the alternatives if any, and make sure the 4.7 versions are installed:
```
sudo update-alternatives --remove-all gcc 
sudo update-alternatives --remove-all gcc 
sudo update-alternatives --remove-all g++
sudo apt-get install gcc-4.7 g++-4.7
```
Check that there is `/usr/bin/gcc-4.6`, `/usr/bin/gcc-4.7`  and  `/usr/bin/gcc`:
```
ls /usr/bin/gcc*
```
Include the different alternatives with different priorities:
```
`sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.6 10`
`sudo update-alternatives --install /usr/bin/gcc gcc /usr/bin/gcc-4.7 20`
`sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.6 10`
`sudo update-alternatives --install /usr/bin/g++ g++ /usr/bin/g++-4.7 20`
`sudo update-alternatives --install /usr/bin/cc cc /usr/bin/gcc 30`
`sudo update-alternatives --set cc /usr/bin/gcc`
`sudo update-alternatives --install /usr/bin/c++ c++ /usr/bin/g++ 30`
`sudo update-alternatives --set c++ /usr/bin/g++`
```
Check which are now the automatic versions (should be 4.7):
```
`sudo update-alternatives --config gcc`
`sudo update-alternatives --config g++`
```
If everything is correct, now clean and try again the cmake that gave you the error, e.g.: 
```
`cmake clean`
`cmake ../cpp-ethereum -DCMAKE_BUILD_TYPE=Release`
```

#### "Linking CXX executable eth" error due to libleveldb-dev:
Solution found in:
http://forum.ethereum.org/discussion/comment/905/#Comment_905

### 13.04

Works with build instructions as per the Wiki

####Linking against the correct version of Cryptopp

If during the build process you get `undefined reference to vtable for CryptoPP::SHA3` linking errors, you may be linking against the wrong version of the Cryptopp library. Please check that your cpp-ethereum, cpp-ethereum-build and cryptopp562 are all in the same directory, then remove the system version of librypto++-dev

`apt-get remove libcrypto++-dev`

Check the output of this command: you may need to remove some directories omitted by `apt-get remove` manually. Recompile, and hopefully now the build will link against the correct version of Cryptopp. More info can be found  [here](https://github.com/ethereum/cpp-ethereum/issues/46#issuecomment-37817319)

## Debian
### Wheezy
Works similar to Ubuntu, but needs newer versions of libboost and libminiupnpc. The following creates a headless build:
* Install the following packages:
```
sudo apt-get install build-essential libgmp-dev libgmp3-dev libcrypto++-dev \
  git cmake  automake libtool libleveldb-dev yasm unzip python-all-dev libbz2-dev
```
Create a directory for the libraries which will be built, as you probably don't want them as system libraries. This will be used as a prefix for the builds. Add `<prefix>/lib` and `<prefix>/usr/lib` to your LD_LIBRARY_PATH. Add `<prefix>/include` and `<prefix>/usr/include` to your C_INCLUDE_PATH and CPLUS_INCLUDE_PATH.

Download miniupnpc-1.6.20120502.tar.gz from http://miniupnp.tuxfamily.org/ , unpack and build it. Install it with `PREFIX=<prefix> make install`

Make sure you have following packages installed:
`python-all-dev` and `libbz2-dev`

Download boost_1_55_tar.bz2 from boost.org. Build according to the instructions and install with `b2 install --prefix=<prefix>`

Build cryptopp562 and SECP256k1 according to the Ubuntu-instructions.

Pull the ethereum source from git and edit the file cpp-ethereum/CMakeLists.txt. Add your prefix-dir at a location of your choice `LINK_DIRECTORIES(<prefix>/lib)`

The rest works like on Ubuntu. Don't forget to add `-DHEADLESS=1` to the cmake-call! 

## Other Distributions

The current ethereum client depends on an older version of libminiupnpc. The client has been successfully tested with libminiupnpc 1.6.2 which is the version Ubuntu currently uses.
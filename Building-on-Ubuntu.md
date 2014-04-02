This page assumes you want to build the bleeding-edge version of Ethereum. 
If you want to build a proof-of-concept release see [[Building on Ubuntu (Proof of Concept)]].

Other versions should work very similarly, but they're not yet tested. (Feel free to edit this page with your experiences/tips/fixes.)

##Dependencies from deb repo

Before you begin, update your repositories:
```
sudo apt-get update && sudo apt-get upgrade
```

Install the package dependencies. This is slighlty different for Ubuntu versions.

### Trusty 14.04 

```
sudo apt-get install build-essential g++-4.8 automake libtool unzip git cmake # for build
sudo apt-get install libncurses5-dev libgmp-dev libgmp3-dev libboost-all-dev
 libleveldb-dev yasm libminiupnpc-dev # for ethereum
sudo apt-get install qtbase5-dev qt5-default qtdeclarative5-dev # for GUI. No need for cli only headless build
```

### Wheezy 13.04 and Saucy 13.10

```
sudo apt-get install build-essential g++-4.8 automake libtool unzip git cmake # for build
sudo apt-get install libncurses5-dev libgmp-dev libgmp3-dev libboost1.53-all-dev libleveldb-dev yasm libminiupnpc-dev # for ethereum
sudo apt-get install qtbase5-dev qt5-default qtdeclarative5-dev # for GUI. No need for cli only headless build
```

### Precise 12.04

#NOTE THIS IS UNRESOLVED - build is still failing *** working on it - NOTE#

For this release we need some backports. 
*** Also see http://www.swiftsoftwaregroup.com/upgrade-gcc-4-7-ubuntu-12-04/ for GCC 4.7, which is required.
```
sudo apt-add-repository ppa:ubuntu-sdk-team/ppa && sudo apt-add-repository ppa:apokluda/boost1.53
sudo apt-get install libsnappy-dev 
wget http://launchpadlibrarian.net/148520969/libleveldb-dev_1.13.0-1_amd64.deb && wget http://launchpadlibrarian.net/148520968/libleveldb1_1.13.0-1_amd64.deb && sudo dpkg -i libleveldb*1.13.0-1*deb
```

## Cryptopp 5.6.2 install from source

Then grab, build, and install the latest cryptopp. Note that even on 14.04, ubuntu package for `libcrypto++-dev` has cryptopp v5.6.1 only. You definitely need 5.6.2:

```
mkdir cryptopp562
cd cryptopp562
wget http://www.cryptopp.com/cryptopp562.zip
unzip cryptopp562.zip
CXX="g++ -fPIC"
make dynamic
sudo make install
cd ..
```

## Building the client

```
git clone https://github.com/ethereum/cpp-ethereum
mkdir cpp-ethereum-build
cd cpp-ethereum-build
cmake .. -DCMAKE_BUILD_TYPE=Release
make
sudo make install
```

If you're not interested in the GUI parts of Ethereum, then you can compile the command line interface (CLI) client with a purely headless build:

```
cmake ../cpp-ethereum -DCMAKE_BUILD_TYPE=Release -DHEADLESS=1
```

If you do a headless build, there's no need to install the Qt dependencies mentioned earlier.

## Start 

Command line interface client (see [[Using-Ethereum-CLI-Client]]):

```
eth
```

Once done, you might then [[Configure a Server]]

start AlethZero to run the experimental Ethereum GUI client (also see [[Using AlethZero]]).

```
alethzero
```
If you're updating from a previous version and you find you get errors when running, delete your old block chain before restarting:

```
rm -rf ~/.ethereum
```


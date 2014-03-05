This page assumes you want to build the bleeding-edge version of Ethereum. If you want to build a proof-of-concept release see [[Building on Ubuntu (Proof of Concept)]].

To build the very latest version of Ethereum (++), we'll assume you have Ubuntu Linux 13.10. Other versions should work very similarly, but they're not yet tested. (Feel free to edit this with your experiences/tips/fixes.)

For 12.04 LTS (precise), we need some backports. *** Also see http://www.swiftsoftwaregroup.com/upgrade-gcc-4-7-ubuntu-12-04/ for GCC 4.7, which is required.
```
sudo apt-add-repository ppa:ubuntu-sdk-team/ppa && sudo apt-add-repository ppa:apokluda/boost1.53
sudo apt-get install libsnappy-dev 
wget http://launchpadlibrarian.net/148520969/libleveldb-dev_1.13.0-1_amd64.deb && wget http://launchpadlibrarian.net/148520968/libleveldb1_1.13.0-1_amd64.deb && sudo dpkg -i libleveldb*1.13.0-1*deb
#NOTE THIS IS UNRESOLVED - 12.04 build is still failing *** working on it - NOTE#
```

Before you begin, update your repositories:
```
sudo apt-get update && sudo apt-get upgrade
```

First grab the easy dependencies:

```
sudo apt-get install build-essential libgmp-dev libgmp3-dev libcrypto++-dev \
  git cmake libboost1.53-all-dev automake libtool libleveldb-dev yasm unzip libminiupnpc-dev \
  qtbase5-dev qt5-default
```

Then grab and build the latest cryptopp:

```
mkdir cryptopp562
cd cryptopp562
wget http://www.cryptopp.com/cryptopp562.zip
unzip cryptopp562.zip
make
cd ..
```

Then build the client;

```
git clone https://github.com/ethereum/cpp-ethereum
mkdir cpp-ethereum-build
cd cpp-ethereum-build
cmake ../cpp-ethereum -DCMAKE_BUILD_TYPE=Release
make
```

If you're not interested in the GUI parts of Ethereum, then you can compile a purely headless build with:

```
cmake ../cpp-ethereum -DCMAKE_BUILD_TYPE=Release -DHEADLESS=1
```

If you do a headless build, there's no need to install the Qt dependencies mentioned earlier.

If you're updating from a previous version and you find you get errors when running, delete your old block chain before restarting:

```
rm -rf ~/.ethereum
```

You might then [[Configure a Server]].

Once done, you can run your experimental Ethereum client with `./alethzero/alethzero`.
Although Mavericks is required for compiling the app, the app has been tested to run on 10.8 and 10.9. 

TODO: xcode-based build. proper linkage of cli tool.

### Prerequisites
* Latest Xcode on Mavericks (tested on 5.0.2) 5A3005
* Homebrew package manager  http://brew.sh
* XQuartz  http://xquartz.macosforge.org/landing/

### Install dependencies (homebrew)
    brew install boost --c++11  # this takes awhile
    brew install cmake qt5 cryptopp miniupnpc leveldb gmp

### Clone source repo and create build folder
    git clone https://github.com/ethereum/cpp-ethereum.git
    mkdir -p build # create build folder ('build' ignored by git)

### Compile 
    cd build
    cmake ../cpp-ethereum
    make -j6
    make install

This will also install the cli tool and libs into /usr/local.
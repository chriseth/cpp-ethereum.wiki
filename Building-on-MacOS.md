Building Ethereum on MacOS currently requires homebrew, XQuartz, and the most recent version of Xcode on Mavericks. Although Mavericks is supported for compiling the app, the app has been tested to run on 10.8 and 10.9. 

TODO: Current repos has a linker issue for cli-based build.

### Prerequisites
* Latest Xcode on Mavericks (tested on 5.0.2) 5A3005
* Homebrew package manager  http://brew.sh
* XQuartz  http://xquartz.macosforge.org/landing/

### Install dependencies (homebrew)
brew install boost --c++11  # this takes awhile
brew install qt5 cryptopp miniupnpc leveldb gmp

### Compiling
  git clone https://github.com/ethereum/cpp-ethereum.git
  mkdir cpp-ethereum-build
  cd cpp-ethereum-build
  cmake ../cpp-ethereum
  make -j6

The application binary will be in a directory called Debug.

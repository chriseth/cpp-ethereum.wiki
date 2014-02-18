### Cross-compiling with MinGW64

Create fresh ubuntu 14.04 (Trusty Tahr) VM:

[[http://cdimage.ubuntu.com/daily-live/current/trusty-desktop-amd64.iso]]

See [[http://ubuntu.com]] for more details on installing Ubuntu.

Set up a crossbuild environment as described in [[Setting-up-prebuilt-crossbuild-environment]], or for full instructions on how to set up the environment from scratch, [[Setting-up-crossbuild-environment-from-scratch]].

```
Build cpp-ethereum:

$ git clone https://github.com/ethereum/cpp-ethereum
$ mkdir cpp-ethereum-build
$ cd cpp-ethereum-build
$ cmake ../cpp-ethereum -DTARGET_PLATFORM=w64
$ make
$ cd ..
```

### Compiling with Visual Studio Express 2013

Ensure you have installed:
- [Visual Studio Express 2013](http://www.microsoft.com/en-gb/download/details.aspx?id=40787)
- On PATH: [bash, git, git-svn, wget](http://cygwin.com/install.html), [7z](http://www.7-zip.org/download.html)

Clone and checkout "develop" branch of cpp-ethererum into an empty folder:
```
$ git clone git@github.com:ethereum/cpp-ethereum.git
$ cd cpp-ethereum
$ git checkout -b develop origin/develop
$ cd ..
```
Execute (or otherwise run the commands) in the bash script [boostrap.sh](https://github.com/ethereum/cpp-ethereum/blob/develop/windows/bootstrap.sh):
```
$ cpp-ethereum/windows/bootstrap.sh
```
This will take a long time, mostly fetching, unpacking and compiling boost. The script is just a list of commands, it's not smart enough to recover from errors so if something goes wrong you'll need to sort it out manually.

Open and compile cpp-ethereum/windows/Ethereum.sln with Visual Studio 2013.

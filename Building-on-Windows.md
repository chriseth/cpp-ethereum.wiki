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
- [Visual Studio Express 2013 *](http://www.microsoft.com/en-gb/download/details.aspx?id=40787)
- [Git for Windows 1.9.0+ **](http://msysgit.github.io/)
- [7z (added to PATH)](http://www.7-zip.org/download.html)

* Visual Studio Professional 2013 should also work, but this has not been tested.

** Git for Windows includes (among other things) git, sed, curl which are needed for the build-script, plus perl-5.8 which is needed to compile Qt. The [Qt build instructions](http://qt-project.org/wiki/Building_Qt_5_from_Git) state that ActivePerl, ActivePython and Ruby are all required, however I've not found that to be necessary.

Execute the following commands within Git Bash to download and compile Ethereum and all it's dependencies to the current directory:
```
$ curl -O https://raw.github.com/ethereum/cpp-ethereum/develop/windows/bootstrap.sh
$ ./bootstrap.sh
```

This will fetch about 300MB of sources and take up to about an hour to compile. It should then be possible to compile and debug by opening Ethereum.sln with Visual Studio 2013. Updating cpp-ethereum using Git should not require a recompile of Qt and Boost unless additional libraries are needed. Should this happen I'll update bootstrap.sh to incrementally compile the missing dependencies.

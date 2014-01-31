To build Ethereum (++), we'll assume you have Ubuntu Linux 13.04. Other version should work very similarly, but they're not yet tested. (Feel free to edit this with your experiences/tips/fixes.)

Before you begin, update your repositories:
```
sudo apt-get update && sudo apt-get upgrade
```

First grab the easy dependencies:

```
sudo apt-get install build-essential libgmp-dev libgmp3-dev libcrypto++-dev \
  git cmake libboost-all-dev automake libtool libleveldb-dev yasm unzip libupnp-dev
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

Then grab and build the SECP256k1 crypto lib:

```
wget http://gavwood.com/secp256k1.tar.bz2
tar xjf secp256k1.tar.bz2
cd secp256k1
./configure && make
cd ..
```

Then finally build the client:

```
git clone https://github.com/ethereum/cpp-ethereum
mkdir cpp-ethereum-build
cd cpp-ethereum-build
cmake ../cpp-ethereum -DCMAKE_BUILD_TYPE=Release
make
cd ..
```

You might set up a server by editing `rc.local` and inserting:

```
/home/ubuntu/serv.sh &
```

And then writing the file accordingly:

```
cat > /home/ubuntu/serv.sh << EOF
#!/bin/bash
cd /home/ubuntu/cpp-ethereum-build/eth
while [ 1 ]; do
  HOME=/home/ubuntu sudo -u ubuntu ./eth -m peer -x 256 -l 30303 -m off -v 1 > /home/ubuntu/eth.log
  mv /home/ubuntu/eth.log /home/ubuntu/eth.log-\$(date +%F_%T)
done
EOF
chmod +x /home/ubuntu/serv.sh
```
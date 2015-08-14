Building an engine
==================

Current build system of engine was developed in order to be included into OpenSSL source tree. 
So you need configured and build openssl source tree handy in order to build engine. 

1. Unpack openssl source
2. Build it

        cd openssl-1.0.2
        ./config shared zlib
        make

3. Clone engine sources side by side with openssl source tree

        git clone https://github.com/gost-engine/engine.git
        cd engine

4. Run make, specifying top of openssl source tree as TOP variable in the Makefile

        make TOP=../openssl-1.0.2d


 

     
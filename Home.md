Welcome to the engine wiki!
============================

engine is a loadable module for [openssl](http://www.openssl.org) library, which provides some extra functionality, such as hardware cryptoaccelerator support.

This engine provides extra cryptoalgorithms - Russian national standard (GOST) algorithms.

Old version of this engine is included  into OpenSSL distribution in the engine/ccgost directory.

This project aims to extend and improve this engine and bring it up to date with newer standards.

Mailing list
------------

This project have mailing list. See [list archive page](http://www.wagner.pp.ru/list-archives/openssl-gost/).
Send message to [openssl-gost+subsribe@lists.wagner.pp.ru](mailto:openssl-gost+subscribe@lists.wagner.pp.ru) 
to subscribe and [openssl-gost+help@lists.wagner.pp.ru](mailto:openssl-gost+help@lists.wagner.pp.ru) for list manager information.

Discussion in the mailing list is mainly in Russian.

Status of the GOST support
--------------------------
Unfortunately, it is not enough to have protocol implementation handy in order to use algorithms in some protocol. There also needed support of plugging new algorithms in the protocol implementation. Moreover, even if protocol is fully supported by crypto library, some application can forbid use of new algorithms by calling
some algorithm-specific APIs instead of generic ones.


* Support for various [[protocol status|protocols]], supported by Openssl itself 
* Support for GOST-enabled protocols in various opensource [[application status|applications]].

Relevant Standards
------------------

Older GOST algorithms are described in the IETF RFCS

* [RFC 5830](http://www.ietf.org/rfc/rfc5830.txt) GOST 28147-89 encryption and MAC algorithm
* [RFC 5831](http://www.ietf.org/rfc/rfc5831.txt) GOST R 34.11-94 hash algorithm
* [RFC 5832](http://www.ietf.org/rfc/rfc5832.txt) GOST R 34.10-2001 digital signature algorithm  

Usage of these algorithms in internet applications in 

* [RFC 4357](http://www.ietf.org/rfc/rfc4357.txt) Parameters and modes of operation.
* [RFC 4490](http://www.ietf.org/rfc/rfc4490.txt) SMIME
* [RFC 4491](http://www.ietf.org/rfc/rfc4491.txt) X509 PKI
* *Here should be url for latest GOST TLS draft*

Newer (2012) algorithms:

* [RFC 7091](https://tools.ietf.org/html/rfc7091) GOST R 34.10-2012 digital signature
* [RFC 6986](https://tools.ietf.org/html/rfc6986) GOST R 34.11-2012 hash function
* *More references to follow*

* [Assigned Oids](http://tk26.ru/methods/OID_TK_26/index.php) (in Russian)
* [Documents describing the usage of Russian GOST in different protocols](http://tk26.ru/methods/recommendation/) (in Russian)

Building and installing an engine
------------------
See [[Building]]

Using an engine
---------------
Typical usage cases are described in [README.gost](../blob/master/README.gost) file in the sources.

Test suite
----------

Description of the [[TestSuite]]




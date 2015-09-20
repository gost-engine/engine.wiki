Test Suite
==========

Test suite is developed in the **object\_db** branch along with
standalone build system (autoconf based).

Test suite is written in Perl language, using Test::More and
TAP::Harness modules, which are part of the Perl distribution. Perl is
required for building OpenSSL anyway.

Current development branch of the OpenSSL includes OpenSSL::Test module
which extends Test::More. But we don't user it because standalone build
system is intended to allow building of new version of engine with
already released versions of OpenSSL.

Tests are based around openssl command line utility, because Perl
doesn't offer standard way of calling functions from dynamic libraries
(in difference of Python or Ruby).

Test suite is intended to allow testing of any engine which implements
GOST algorithms and provides compatible interface. If your engine is not
named `gost` use ENGINE\_NAME environment variable to override engine
name.

Naming conventions
------------------

Scripts are named `NN-name.t`, where  NN is some two-digit number and
name reflects semantic of the test.

Script `run\_tests` executes all files with the .t extension in
lexicographical order, so tests are executed according to their numbers.



Currently written scripts
-------------------------

* 00-engine.t - tests loading of engine via command line and via
  configuration file. It would fail with engine is not named gost, or
  set of capabilities changed. To test other engine put file 
  `$ENGINE_NAME.info` into test directory. This file should contain
  expected output of `openssl engine -c`.

* 01-digest.t - tests digest algorithms.

* 02-mac.t - tests MAC (imitovstavka) algorigms

* 03-encrypt.t - test symmetric encryption. For each combination of
  algorithm parameters and cipher mode test if expected ciphertext is
  computed from certain plaintext and key and that this ciphertext can
  be decrypted into original plaintext.

* 04-pkey.t - private/public keypair generation and output testing. If
  engine doesn't use PKCS#8 files to store keys, and need some
  additional provisions to generate keys (such as hardware token control
  utility), there place `$ENGINE\_NAME-keygen` script into test
  directory.

* 05-sign,t - test signature generation and verification. Tests
  verification of prepared signature with known public key, 
  making signature with newly generated key and verifying it. 

* 06-derive.t -tests key derivation VKO algorithms.
  

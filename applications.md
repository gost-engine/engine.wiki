Application status
==========================

Legend
------

* version number means that feature is supported in the application, out of the box starting with particular version
* **config** means that application needs patch, which would make it to load OpenSSL config
* **patch** means that non-trivial patch is required, but it is available. (**Note to contributors**: *make word patch a link to patch page*)
* **no** means that something prevent us to make this application to work with GOST

Application | 2001 suites | 2012 suites 
------------|-------------|-------------
PostgreSQL  | 8.4.0       | ?
stunnel     | 4.15        | ?
apache 2.2  | patch       | ?
apache 2.4  |  ?          | ?
nginx       | works (don't know since what version)  | ?
dovecot     | config      | ?
postfix     | config      | ?
wget        | config      | ?
lynx        | config      | ?
mutt        | config      | ?
openvpn     | patch       | ?



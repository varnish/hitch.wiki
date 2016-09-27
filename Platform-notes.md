As Hitch is strongly dependent on the security of the underlying openssl version, here are some platform notes on which versions are available where.

From https://www.openssl.org/policies/releasestrat.html : (retrieved 2016-09-27)
```
Version 1.1.0 will be supported until 2018-08-31.
Version 1.0.2 will be supported until 2019-12-31 (LTS).
Support for version 1.0.1 will cease on 2016-12-31. No further releases of 1.0.1 will be made after that date. Security fixes only will be applied to 1.0.1 until then.
Version 1.0.0 is no longer supported.
Version 0.9.8 is no longer supported.
```

Platforms:
* RHEL5 / CentOS 5: 0.9.8 - maintained by redhat?
* Ubuntu 12.04 (precise): openssl 1.0.1 - maintained by ubuntu security team?
* (tbd)



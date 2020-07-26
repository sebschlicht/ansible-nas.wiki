This page describes the configuration options and notable design decisions of the NAS' SSH server.

## Security

The following steps have been applied in order to harden the OpenSSH server:

* restrict authentication methods to RSA public key authentication
* disable forwarding
* restrict login to initially created users

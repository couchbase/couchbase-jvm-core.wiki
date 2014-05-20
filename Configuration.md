This page covers basic and advanced configuration of the java SDK and the core package.

## SSL
The core supports SSL against Couchbase Server 3.0, but it is disabled by default since it is a EE only feature. To get it up and running two things need to be in place:

1. Put the certificate in the java key store (JKS).
2. Enable SSL through configuration and point it to the key store.

### Certificate Management
Java provides the `keytool` command which allows you to list and manage stored certificates in the keystore.

### Enabling SSL
SSL needs to be enabled and pointed to the keystore (with an optional but recommended password).

```
com.couchbase.client.core.bootstrap {
    sslEnabled = true
    sslKeystoreFile = /path/to/keystore/file
    sslKeystorePassword = mypass
}
```
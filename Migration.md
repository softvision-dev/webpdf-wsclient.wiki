Version 9.0.0 redesigned, restructured and renamed many methods, classes and packages of this library, you should be aware of those changes before migrating.

Let´s discuss those changes, in the order you will most likely encounter them in your implementation:

## [SessionFactory](https://github.com/softvision-dev/webpdf-wsclient/blob/master/src/main/java/net/webpdf/wsclient/session/SessionFactory.java):
You will most likely start with a line, that should look something like this:
```java
try (SomeSessionType<SOME_DOCUMENT_TYPE> session = SessionFactory.createInstance(
  WebServiceProtocol.SOME_PROTOCOL, new URL("http://localhost:8080/webPDF/"))
) {
```

The _SessionFactory_ still is your entry point and you will still call _createInstance()_ to acquire a wsclient Session. But it´s parameters have changed:
```java
try (SomeSessionType<SOME_DOCUMENT_TYPE> session = SessionFactory.createInstance(sessionContext, authProvider)) {
```

## [SessionContext](https://github.com/softvision-dev/webpdf-wsclient/blob/master/src/main/java/net/webpdf/wsclient/session/connection/SessionContext.java):
The _SessionContext_ bundles the configuration of the _WebServiceProtocol_, server URL, _TLSContext_ and _ProxyConfiguration_ to a common object:
```java
SessionContext sessionContext = new SessionContext(WebServiceProtocol.SOAP,"https://localhost:8043/webPDF/")
   .setTlsContext(new TLSContext(TLSProtocol.TLSV1_3, true, new File("AKeystore.file"), "keystorePassword"))
   .setProxy(new ProxyConfiguration("localhost", 8888));
```
It is no longer allowed to set/alter the _TLSContext_ or _ProxyConfiguration_ of a running _Session_, instead both must be known when the session is initialized.
The _WebserviceProtocol_ and the required server URL did not change and the _ProxyConfiguration_ is exactly the same as in prior version, but the _TLSContext_ changed.

### [TLSContext](https://github.com/softvision-dev/webpdf-wsclient/blob/master/src/main/java/net/webpdf/wsclient/session/connection/https/TLSContext.java):
Previously you will probably have used setters like these:
```java
TLSContext tlsContext = new TLSContext();
tlsContext.setAllowSelfSigned(selfSigned);
tlsContext.setTrustStore(keystoreFile, "");
```

The _TLSContext_ no longer allows to iteratively set the different parameters, instead it comes with a number of overloaded constructors, that limit and define the possible, valid combinations:
```java
TLSContext tlsContext = new TLSContext(tlsProtocol, allowSelfSigned, trustStore, trustStorePassword);
tlsContext = new TLSContext(tlsProtocol, allowSelfSigned));
// etc.
```
The parameters itself have remained the same, but it shall be mentioned, that [TLSProtocol](https://github.com/softvision-dev/webpdf-wsclient/blob/master/src/main/java/net/webpdf/wsclient/session/connection/https/TLSProtocol.java) now supports TLSv1.3

## [AuthProvider](https://github.com/softvision-dev/webpdf-wsclient/blob/master/src/main/java/net/webpdf/wsclient/session/auth/AuthProvider.java):

 # work in progress
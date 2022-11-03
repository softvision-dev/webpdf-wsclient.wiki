When providing a "TLSContext" to the "SessionFactory" you can create a secured HTTPS session.

**Be aware:** TLS is the official successor of SSL, the webPDF wsclient library only supports the protocol versions:
- TLSv1, TLSv1.1, TLSv1.2 
 
Initializing a session´s TLSContext is identical for SOAP and REST (except for the selected WebServiceProtocol), hence only an usage example for REST is provided:
```java
TLSContext tlsContext = new TLSContext()
   // When setting the following option to true, using self-signed certificates is acceptable to secure the connection.
   // (Default: false)
   .setAllowSelfSigned(true)
   // Selects the TLS protocol used for the connection. (Default: TLSv1.2).
   .setProtocol(TLSProtocol.TLSV1_2)
   // A truststore (keystore) contains a selection of certificates, that are deemed trustworthy by the client. 
   // The client shall deny accessing targets, that don´t use one of the hereby defined certificates.
   // (Default: null => don´t use a truststore.)
   .setTrustStore(keyStoreFile, "keystorePassword");
// When creating the session instance the tlsContext is set - use a "https" URL and also make sure, that the provided Port 
// (in this example port 8443) actually has been setup as a secure HTTPS port for your webPDF server.
try (RestSession<RestDocument> session = SessionFactory.createInstance(
     WebServiceProtocol.REST,
     new URL("https://localhost:8443/webPDF"),
     tlsContext
)) {
   ...
}
``` 
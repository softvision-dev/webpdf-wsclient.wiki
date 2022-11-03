When providing a "TLSContext" to the "SessionFactory" you can create a secured HTTPS session.

**Be aware:** TLS is the official successor of SSL, the webPDF wsclient library only supports the protocol versions:
- TLSv1, TLSv1.1, TLSv1.2 
 
```java
TLSContext context = TLSContext.createDefault()
   .setAllowSelfSigned(true)
   .setProtocol(TLSProtocol.TLSV1_2)
   .setTrustStore(keyStoreFile, "keystorePassword");
try (RestSession session = SessionFactory.createInstance(
     WebServiceProtocol.REST,
     new URL("https://localhost:8443/webPDF"),
     context
    )) {
   ...
}
``` 
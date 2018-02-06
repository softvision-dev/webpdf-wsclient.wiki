The SessionFactory offers a method to create a secure HTTPS Session via the "TLSContext" class. TLS is the official successor of SSL and the webPDF wsclient library does only support the protocol versions:
- TLSv1, TLSv1.1, TLSv1.2 
 
 ```java
 TLSContext context = TLSContext.createDefault()
    .setAllowSelfSigned(true)
    .setProtocol(TLSProtocol.TLSV1_2)
    .setTrustStore(testResources.getResource("keystore.jks"), "keystorePassword");
 try (RestSession session = SessionFactory.createInstance(
        WebServiceProtocol.REST,
        new URL("https://localhost:8443/webPDF"),
        context)
     ) {
    session.login();
    executeConverter(session);
 }
 ``` 
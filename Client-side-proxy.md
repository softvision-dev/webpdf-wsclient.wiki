To route your requests through a client side proxy, you can set a "ProxyConfiguration" for your active REST or SOAP session by providing the proxy server´s hostname and port.

The usage is identical for REST and SOAP - hence only a REST usage example shall be provided:
```java
try (RestSession<RestDocument> session = SessionFactory.createInstance(
     WebServiceProtocol.REST,
     new URL("http://localhost:8080/webPDF/")
    )) {
   // Select the proxy server via hostname and port
   session.setProxy(new ProxyConfiguration("127.0.0.1", 8888));
   ...
} catch (ResultException e){
   ...
} catch (IOException e) {
   ...
}
```
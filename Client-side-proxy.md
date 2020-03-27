Beginning with version 2.0.1 you can route your requests through a client side proxy, by setting a ProxyConfiguration object for your active REST or SOAP session. (providing the proxy's hostname and port)

## Usage for SOAP
```java
// Prepare the session by selecting the webPDF SOAP interface
try (Session session = SessionFactory.createInstance(
     WebServiceProtocol.SOAP,
     new URL("http://localhost:8080/webPDF/")
   )) {
   // Select the proxy server via hostname and port
   session.setProxy(new ProxyConfiguration("127.0.0.1", 8888));
   ...
} catch (ResultException e){
   // When encountering a ResultException you can retrieve the error code like this:
   String resultMessage = e.getResult().getMessage(); 
   int errorCode = e.getResult().getCode());
   ...
} catch (IOException e) {
   ...
}
```

## Usage for REST
```java
// Prepare the session by selecting the webPDF REST interface
try ( RestSession session= SessionFactory.createInstance(
     WebServiceProtocol.REST,
     new URL("http://localhost:8080/webPDF/")
    )){
   // Select the proxy server via hostname and port
   session.setProxy(new ProxyConfiguration("localhost", 8888));
   ...
} catch (ResultException e){
   // When encountering a ResultException you can retrieve the error code like this:
   String resultMessage = e.getResult().getMessage(); 
   int errorCode = e.getResult().getCode());
   ...
} catch (IOException e) {
   ...
}
```
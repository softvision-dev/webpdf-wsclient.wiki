Previous examples - in this wiki - assumed a webPDF server, that allowed for an anonymous user login - meaning the server grants access to unauthenticated users. Depending on you server configuration anonymous logins may be disallowed.

Should the server require a [login via username and password](https://portal.webpdf.de/webPDF/help/doc/en/configuration/configuration_files/configuration_user.html), you can use "credentials" to provide matching authentication material.

Via REST:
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

Via SOAP:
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

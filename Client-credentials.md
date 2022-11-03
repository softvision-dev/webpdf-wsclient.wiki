Previous examples - in this wiki - assumed a webPDF server, that allowed anonymous user logins - meaning the server grants access to unauthenticated (unknown) users. Depending on you server configuration anonymous logins may be disallowed.

Should the server require a [login via username and password](https://portal.webpdf.de/webPDF/help/doc/en/configuration/configuration_files/configuration_user.html), you can use "credentials" to provide matching authentication material, to authorize your current session, to access webservices in the name of said user.

### Usage via REST:
```java
try (RestSession<RestDocument> session = SessionFactory.createInstance(
     WebServiceProtocol.REST,
     new URL("http://localhost:8080/webPDF/")
)) {
   // Provide the credentials to your session.
   UsernamePasswordCredentials userCredentials = new UsernamePasswordCredentials(
     "User123",
     "password"
   );
   session.setCredentials(userCredentials);

   session.login();
   ...
} catch (ResultException e){
   ...
} catch (IOException e) {
   ...
}
```

### Usage via SOAP:
```java
try (SoapSession<SoapDocument>  session = SessionFactory.createInstance(
     WebServiceProtocol.SOAP,
     new URL("http://localhost:8080/webPDF/")
)) {
   // Provide the credentials to your session.
   UsernamePasswordCredentials userCredentials = new UsernamePasswordCredentials(
     "User123",
     "password"
   );
   session.setCredentials(userCredentials);
   ...
} catch (ResultException e){
   ...
} catch (IOException e) {
   ...
}
```

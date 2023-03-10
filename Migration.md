Version 9.0.0 redesigned, restructured and renamed many methods, classes and packages of this library, you should be aware of those changes before migrating.

Let´s discuss those changes, in the order you will most likely encounter them in your implementation:

### SessionFactory:
You will most likely start with a line, that should look something like this:
```java
try (RestSession<RestDocument> session = SessionFactory.createInstance(
  WebServiceProtocol.SOME_PROTOCOL, new URL("http://localhost:8080/webPDF/"))
) {
```
 # work in progress
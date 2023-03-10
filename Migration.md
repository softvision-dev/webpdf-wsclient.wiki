Version 9.0.0 redesigned, restructured and renamed many methods, classes and packages of this library, you should be aware of those changes before migrating.

Let´s discuss those changes, in the order you will most likely encounter them in your implementation:

### SessionFactory:
You will most likely start with a line, that should look something like this:
```java
try (RestSession<SOME_DOCUMENT_TYPE> session = SessionFactory.createInstance(
  WebServiceProtocol.SOME_PROTOCOL, new URL("http://localhost:8080/webPDF/"))
) {
```

The _SessionFactory_ still is your entry point and you will still call _createInstance()_ to acquire a wsclient Session. But it´s parameters have changed:
```java
try (RestSession<RestDocument> session = SessionFactory.createInstance(sessionContext, authProvider)) {
```

 # work in progress
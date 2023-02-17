Version 9.0.0 redesigned, restructured and renamed many methods, classes and packages of this library, you should be aware of those changes before migrating.

Let´s discuss those changes, in the order you will most likely encounter them in your implementation:

### SessionFactory:
You will most likely start with a line, that should look something like this:
```java
try (RestSession<RestDocument> session = SessionFactory.createInstance(
  WebServiceProtocol.SOME_PROTOCOL, new URL("http://localhost:8080/webPDF/"))
) {
```

And you will see, that not much has changed about this line itself - this still is the way to request a REST or SOAP session in 9.0.0.
The SessionFactory still can be found in package **"net.webpdf.wsclient.session"** and still provides two static methods, that allow to either establish a HTTP connection to your webPDF server:
```java
public static <T extends Session> T createInstance(
  @NotNull WebServiceProtocol webServiceProtocol, @NotNull URL url
)
```

or a HTTPS connection - by providing an additional TLSContext:
```java
public static <T extends Session> T createInstance(
  @NotNull WebServiceProtocol webServiceProtocol, @NotNull URL url, @Nullable TLSContext tlsContext
)
```

The first incompatibilities you will encounter:
- The enumeration _"WebServiceProtocol"_ has been moved to **"net.webpdf.wsclient.webservice"** otherwise it has remained the same.\
This package - however - you should keep in mind for later, as it now contains all things concerning the webservice call itself.

- And the configuration type _"TLSContext"_ and it´s parameter types have been relocated to **"net.webpdf.wsclient.session.connection.https"**.

For now, just adapt your imports accordingly.

### Login and credentials:
If your server required credentials to login, your next lines may look something like this:
```java
UsernamePasswordCredentials userCredentials = new UsernamePasswordCredentials("username", "password");
session.setCredentials(userCredentials);
```
possibly followed by "session.login();" for REST.\
Nothing has changed for those lines and nothing requires adaptations here, but you may want to have a closer look at the overloaded methods _"setCredentials"_ (SOAP) and _"login"_ (REST), which have been described in a previous chapter of this wiki: [OAuth2](https://github.com/softvision-dev/webpdf-wsclient/wiki/OAuth2).\
Those overloaded methods now provide alternatives to the "classical" user credentials.

### Proxy Configuration:
Should you require to configure a client side proxy like this:
```java
session.setProxy(new ProxyConfiguration("127.0.0.1", 8888));
```
The line remains exactly the same, but the class _"ProxyConfiguration"_ has been relocated to package: **"net.webpdf.wsclient.session.connection.proxy"**.

### Webservice Factory:
No matter whether you are using REST or SOAP - the next thing a wsclient user will do, is to create a webservice instance:
```java
SomeWebService<SomeDocumentType> webService = WebServiceFactory.createInstance(
  session, WebServiceType.SOME_WEBSERVICE_TYPE
);
```
The "WebServiceFactory" itself can now be found in package: **"net.webpdf.wsclient.webservice"**.

You will also encounter the following changes:
#### DocumentTypes
- The generic Document type, that you will select for you webservice has been relocated to either: **"net.webpdf.wsclient.session.soap.documents"** (in case of the _"SoapDocument"_) or to **"net.webpdf.wsclient.session.rest.documents"** (in case of the _"RestDocument"_).
- You may also recognize, that _"SoapDocument"_ and _"RestDocument"_ are now interface types, instead of the actual implementations: _"SoapWebServiceDocument"_ and _"RestWebServiceDocument"_, found in the same packages.

#### WebServiceType
- The _"WebServiceType"_ enumeration has been relocated to: **"net.webpdf.wsclient.webservice"** otherwise it has not been changed.

### Selecting the source document:
The method to set the source document has been renamed to _"setSourceDocument"_ and it shall be done in this manner now:
#### REST:
```java
webService.setSourceDocument(session.getDocumentManager().uploadDocument(file));
```
The _"DocumentManager"_ itself can now be found in package: **"net.webpdf.wsclient.session.rest.documents.manager"**. (Even though you will most likely access it, using your session instance - as seen above.)

#### SOAP:
```java
webService.setSourceDocument(new SoapWebServiceDocument(file.toURI(), fileOut));
```
As already mentioned: _"SoapDocument"_ now is an interface type and may no longer be instantiated directly. Use the _"SoapWebServiceDocument"_ implementation instead, which can be found in package: **"net.webpdf.wsclient.session.soap.documents"** and is otherwise identical to the _"old SoapDocument"_.

### Parameterization
#### SOAP:
The parameterization for you SOAP webservice calls has not changed much and you still will be able to parameterize a webservice in the same way:
```java
webService.getOperationParameters().setPages("1-5");
webService.getOperationParameters().setEmbedFonts(true);

webService.getOperationParameters().setPdfa(new PdfaType());
webService.getOperationParameters().getPdfa().setConvert(new PdfaType.Convert());
webService.getOperationParameters().getPdfa().getConvert().setLevel(PdfaLevelType.LEVEL_3B);
webService.getOperationParameters().getPdfa().getConvert().setErrorReport(PdfaErrorReportType.MESSAGE);

#### REST:
The REST interface is now using it´s own set of Parameter types, which are generated using the webPDF [webPDF openAPI definition](https://portal.webpdf.de/webPDF/help/doc/en/openapi.html). You can find those types in package **"net.webpdf.wsclient.openapi"**. The logic itself has not changed much, but be aware that all types have changed:
```java
webService.getOperationParameters().setPages("1-5");
webService.getOperationParameters().setEmbedFonts(true);

OperationPdfa pdfa = new OperationPdfa();
webService.getOperationParameters().setPdfa(pdfa);
OperationConvertPdfa convertPdfa = new OperationConvertPdfa();
pdfa.setConvert(convertPdfa);
convertPdfa.setLevel(OperationConvertPdfa.LevelEnum._3B);
convertPdfa.setErrorReport(OperationConvertPdfa.ErrorReportEnum.MESSAGE);
```

#### Billing, Password and Settings (REST and SOAP)
Be aware that you can now access the webservice independent "billing", "password" and "settings" like so:
```java
webService.getPassword();
webService.getBilling();
webService.getSettings();
```
Instead of searching for those settings via _"getOperationData()"_

## work in progress

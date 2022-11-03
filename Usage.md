The webPDF server provides a broad palette of webservices - too many to describe the interface for each of them here.
But you can find a description of all [webservices](https://portal.webpdf.de/webPDF/help/doc/en/programming/webservice_general.html) in our user manual.
You might find our [parameter documentation](https://portal.webpdf.de/webPDF/help/doc/en/openapi.html#tag/converter) helpful as well. 

Further we want to provide two simple usage examples for the wsclient library:

### Usage with SOAP
```java
// Prepare the session by selecting the webPDF SOAP interface
try (Session<SoapDocument> session = SessionFactory.createInstance(
     WebServiceProtocol.SOAP,
     new URL("http://localhost:8080/webPDF/")
   )) {   
   // Prepare a webservice call for a webPDF webservice (CONVERTER in this example)
   ConverterWebService<SoapDocument> webService = WebServiceFactory.createInstance(
     session, WebServiceType.CONVERTER
   );
   
   // Make the source and target document known to the prepared webservice call
   File source = new File("./files/lorem-ipsum.docx");
   File target = new File("./result/converter_soap.pdf");
   webService.setSourceDocument(new SoapWebServiceDocument(source.toURI(), target));
   
   // Parameterize the webservice call
   webService.getOperationParameters().setPages("1-4");
   webService.getOperationParameters().setEmbedFonts(true);
   
   webService.getOperationParameters().setPdfa(new PdfaType());
   webService.getOperationParameters().getPdfa().setConvert(new PdfaType.Convert());
   webService.getOperationParameters().getPdfa().getConvert().setLevel(PdfaLevelType.LEVEL_3B);
   webService.getOperationParameters().getPdfa().getConvert().setErrorReport(
      PdfaErrorReportType.MESSAGE
   );
   
   // Execute the webservice call and download the result to the target file
   try (SoapDocument soapDocument = webService.process()) {
      // After calling "process" The file "target" should contain the resulting document.
      // You can use the "SoapDocument" handle to request further information concerning
      // your result document - otherwise the webservice call terminates here.
   }
} catch (ResultException e){
   // When encountering a ResultException you can retrieve the error code like this:
   String resultMessage = e.getResult().getMessage(); 
   int errorCode = e.getResult().getCode());
   Exception actualCause = e.getResult().getException();
   ...
} catch (IOException e) {
   ...
}
``` 

### Usage with REST
```java
// Prepare the session by selecting the webPDF REST interface
try ( RestSession session= SessionFactory.createInstance(
     WebServiceProtocol.REST,
     new URL("http://localhost:8080/webPDF/")
    )){
   // Select source and target files
   File source = new File("./files/lorem-ipsum.docx");
   File target = new File("./result/converter_soap.pdf");
   
   // Connect to the server
   session.login();
   // Upload the source file to the Server and receive a reference to the document
   RestDocument sourceDocument = session.getDocumentManager().uploadDocument(source);
   
   // Prepare a webservice call for a webPDF webservice (CONVERTER in this example)
   ConverterRestWebService webService = WebServiceFactory.createInstance(
      session, WebServiceType.CONVERTER
   );
   
   // Make the source document known to the prepared webservice call
   webService.setDocument(sourceDocument);
   
   // Parameterize the webservice call
   webService.getOperation().setPages("1-4");
   webService.getOperation().setEmbedFonts(true);
   
   webService.getOperation().setPdfa(new PdfaType());
   webService.getOperation().getPdfa().setConvert(new PdfaType.Convert());
   webService.getOperation().getPdfa().getConvert().setLevel(PdfaLevelType.LEVEL_3B);
   webService.getOperation().getPdfa().getConvert().setErrorReport(
      PdfaErrorReportType.MESSAGE
   );
   
   // Execute the webservice call and receive a reference to the result document
   RestDocument resultDocument = webService.process();
   
   // Download the result document to your local file system
   try (FileOutputStream fileOutputStream = new FileOutputStream(target)) {
      session.getDocumentManager().downloadDocument(resultDocument, fileOutputStream);
   }
} catch (ResultException e){
   // When encountering a ResultException you can retrieve the error code like this:
   String resultMessage = e.getResult().getMessage(); 
   int errorCode = e.getResult().getCode());
   ...
} catch (IOException e) {
   ...
}
```

## Version 1.0.1
Be aware, that with the update to version 2.0.0 some parameters have been replaced with proper enumeration types. For example in prior versions such as 1.0.1, the PdfaLevelType would have been set using:
```java
   webService.getOperation().getPdfa().getConvert().setLevel("3b");
```
Which is no longer supported.
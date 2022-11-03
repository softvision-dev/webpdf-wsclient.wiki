The webPDF server provides a broad palette of webservices - too many to describe the interface for each of them here.
But you can find a description of all [webservices](https://portal.webpdf.de/webPDF/help/doc/en/programming/webservice_general.html) in our user manual.
You might find our [parameter documentation](https://portal.webpdf.de/webPDF/help/doc/en/openapi.html#tag/converter) helpful as well. 

The following are basic usage examples that call the "Converter" webservice of a webPDF server via SOAP and REST:

### Usage with SOAP
```java
// Prepare the session by selecting the webPDF SOAP interface
try (Session<SoapDocument> session = SessionFactory.createInstance(
     WebServiceProtocol.SOAP,
     new URL("http://localhost:8080/webPDF/")
   )) {   
   // Prepare a webservice call for a webPDF webservice (CONVERTER in this example)
   ConverterWebService<SoapDocument> webService = WebServiceFactory.createInstance(
     session,
     WebServiceType.CONVERTER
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
   // When encountering a ResultException you can retrieve further information like this:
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
try (RestSession<RestDocument> session = SessionFactory.createInstance(
     WebServiceProtocol.REST,
     new URL("http://localhost:8080/webPDF/")
   )) {   
   // Connect to the server
   session.login();

   // Prepare a webservice call for a webPDF webservice (CONVERTER in this example)
   ConverterRestWebService<RestDocument> webService = WebServiceFactory.createInstance(
     session,
     WebServiceType.CONVERTER
   );

   // Upload the source file to the Server and receive a reference to the document
   // and make the source document known to the prepared webservice call
   File source = new File("./files/lorem-ipsum.docx");
   webService.setSourceDocument(session.getDocumentManager().uploadDocument(source));
   
   // Parameterize the webservice call
   webService.getOperationParameters().setPages("1-4");
   webService.getOperationParameters().setEmbedFonts(true);
   
   OperationPdfa pdfa = new OperationPdfa();
   webService.getOperationParameters().setPdfa(pdfa);
   OperationConvertPdfa convertPdfa = new OperationConvertPdfa();
   pdfa.setConvert(convertPdfa);
   convertPdfa.setLevel(OperationConvertPdfa.LevelEnum._3B);
   convertPdfa.setErrorReport(OperationConvertPdfa.ErrorReportEnum.MESSAGE);
   
   // Execute the webservice call and receive a reference to the result document
   RestDocument resultDocument = webService.process();
   
   // Download the result document to your local file system
   File target = new File("./result/converter_rest.pdf");
   try (FileOutputStream fileOutputStream = new FileOutputStream(target)) {
      session.getDocumentManager().downloadDocument(resultDocument.getDocumentId(), fileOutputStream);
   }
} catch (ResultException e){
   // When encountering a ResultException you can retrieve further information like this:
   String resultMessage = e.getResult().getMessage(); 
   int errorCode = e.getResult().getCode());
   Exception actualCause = e.getResult().getException();
   ...
} catch (IOException e) {
   ...
}
```
The webPDF server provides a broad palette of webservices - too many to describe the interface for each of them here.
But you can find a description of all [webservices](https://www.webpdf.de/fileadmin/user_upload/softvision.de/files/products/webpdf/help/enu/webservice_general.htm) in our user manual.
You might find our [parameter documentation](https://www.webpdf.de/fileadmin/user_upload/softvision.de/files/products/webpdf/help/enu/webservice_parameter.htm) helpful as well. 

Further we want to provide two simple usage examples for the wsclient library:

### Usage with REST
 ```java
 try (Session session= SessionFactory.createInstance(
       WebServiceProtocol.REST,
       new URL("http://localhost:8080/webPDF/")
     )){
    ConverterRestWebService webService = WebServiceFactory.createInstance(
       session, WebServiceType.CONVERTER
    );
 
    File file = new File("./files/lorem-ipsum.docx");
    File fileOut = new File("./result/converter_rest.pdf");
 
    webService.setDocument(session.getDocumentManager().uploadDocument(file));
 
    webService.getDocument().setTargetFile(fileOut);
    webService.getOperation().setPages("1-4");
    webService.getOperation().setEmbedFonts(true);
 
    webService.getOperation().setPdfa(new PdfaType());
    webService.getOperation().getPdfa().setConvert(new PdfaType.Convert());
    webService.getOperation().getPdfa().getConvert().setLevel("3b");
    webService.getOperation().getPdfa().getConvert().setErrorReport(PdfaErrorReportType.MESSAGE);
 
    session.getDocumentManager().downloadDocument(webService.process());
 }catch (IOException|URISyntaxException|JAXBException ex){...
          
 ```
 
### Usage with SOAP
 ```java
 try (Session session = SessionFactory.createInstance(
        WebServiceProtocol.SOAP,
        new URL("http://localhost:8080/webPDF/")
     )) {
    ConverterWebService webService = WebServiceFactory.createInstance(
       session, WebServiceType.CONVERTER
    );
        
    File file = new File("./files/lorem-ipsum.docx");
    File fileOut = new File("./result/converter_soap.pdf");
     
    webService.setDocument(new SoapDocument(file.toURI(), fileOut));             
 
    webService.getOperation().setPages("1-4");
    webService.getOperation().setEmbedFonts(true);
 
    webService.getOperation().setPdfa(new PdfaType());
    webService.getOperation().getPdfa().setConvert(new PdfaType.Convert());
    webService.getOperation().getPdfa().getConvert().setLevel("3b");
    webService.getOperation().getPdfa().getConvert().setErrorReport(PdfaErrorReportType.MESSAGE);
 
    session.getDocumentManager().downloadDocument(webService.process());
 } catch (IOException | URISyntaxException | JAXBException ex) {...
  
 ``` 
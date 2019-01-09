You can clone this repository with 'Git' to your local system. Another way is to download the zip file containing the current version (using the following link or by clicking the "Download ZIP" button on the repo page).

[Download the library as ZIP](https://github.com/softvision-dev/webpdf-wsclient/archive/master.zip)

## Building the project

### IntelliJ
This library is build with the [IntelliJ IDEA IDE](https://www.jetbrains.com/idea/). You can directly open and run the project from inside the IDE. You can use the 'community edition' to build the project. For other IDEs you have to adapt the project accordingly.

### Maven
This project uses Maven as it's Build-Management-Tool. To produce all necessary artifacts, you can simply run:
 
 [Maven](https://maven.apache.org/): mvn clean install
  
## Testing the project
The Maven Build lifecycle, will also cause the execution of some basic unit tests, which will check the proper functionality of all classes contained in this library.

To test the client-server communication with the webPDF server itself, you will have to activate the maven "integration" profile, which will cause the execution of extended integration tests during the "test" phase.
The integration tests will attempt to connect to:
1. The public [webPDF demo portal](https://portal.webpdf.de/webPDF/)
2. A webPDF server running at localhost [http://localhost:8080/webPDF/](http://localhost:8080/webPDF/) which:
   - has an active HTTP "connector" at port 8080
   - has an active HTTPS "connector" at port 8443

For this reason the integration tests require an active internet connection, and a local webPDF installation plus appropriately configured connectors for the latter one.

You can find help concerning the SSL configuration here: [SSL Configuration](https://www.webpdf.de/fileadmin/user_upload/softvision.de/files/products/webpdf/help/enu/server_security_ssl.htm)
### Error codes
The webPDF [error codes](https://www.webpdf.de/fileadmin/user_upload/softvision.de/files/products/webpdf/help/enu/error_codes.htm) shall be wrapped in the server's responses and are representing errors on the server side. The webPDF wsclient implements it's own error codes and exceptions to indicate errors on the client side.

Following is a list of the various possible error codes.

**UNKNOWN_EXCEPTION -1:** Unknown problem. Please contact Support.

**UNKNOWN_WEBSERVICE_PROTOCOL -2:** The Selected webservice protocol is not known. 

**UNKNOWN_WEBSERVICE_TYPE -3:** The selected webservice type is not known.

**INVALID_WEBSERVICE_URL -4:** The given URL does not point to a webPDF webservice.

**INVALID_FILE_SOURCE -5:** The referenced file source is invalid.

**INVALID_OPERATION_DATA -6:** The given operation parameters are invalid.

**INVALID_DOCUMENT -7:** Resolving the document reference failed.

**NO_OPERATION_DATA -8:** No operation data have been given.

**NO_DOCUMENT -9:** No document reference has been given.

**INVALID_URL -30:** The given server URL is invalid.

**HTTP_IO_ERROR -31:** The HTTP request to the webPDF server failed.

**HTTPS_IO_ERROR -32:** The HTTPS request to the webPDF server failed.

**HTTP_EMPTY_ENTITY -33:** The server's response is invalid.

**HTTP_CUSTOM_ERROR -34:** The server's response could not be read.

**UNKNOWN_HTTP_METHOD -35:** The server does not offer access via the selected HTTP method.

**SESSION_CREATE -36:** The session creation failed.

**TO_XML -37:** The given data container could not be translated to XML.

**WSDL_INVALID_FILE -50:** The given file does not contain a valid WSDL structure.

**WSDL_INVALID_URL -51:** The given URL does not contain a valid WSDL structure.

**SOAP_EXECUTION -52:** The execution of the SOAP request failed.
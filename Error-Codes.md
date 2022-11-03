The webPDF [error codes](https://www.webpdf.de/fileadmin/user_upload/softvision.de/files/products/webpdf/help/enu/error_codes.htm) shall be wrapped in the server's responses and are representing errors on the server side. The webPDF wsclient implements it's own error codes and exceptions to indicate errors on the client side.

Following is a list of the various possible error codes.

**NONE 0:** No error has occurred, the webservice executed successfully.

**UNKNOWN_EXCEPTION -1:** An unexpected Exception has occurred, the wsclient does not define a matching fallback behaviour for the situation.

**UNKNOWN_WEBSERVICE_PROTOCOL -2:** The selected webservice protocol is unknown, currently only SOAP or REST are supported.

**UNKNOWN_WEBSERVICE_TYPE -3:** The selected webservice type is unknown, the wsclient ist not prepared to execute requests to that endpoint. Possibly the selected wsclient version does not match that of your webPDF server?

**INVALID_WEBSERVICE_URL -4:** The selected URL does not point to a valid webPDF webservice, please check the given server location and whether the server is running.

**INVALID_FILE_SOURCE -5:** The selected file resource could not be read, please check whether it exists and is accessible.

**INVALID_OPERATION_DATA -6:** The operation data could not be translated to a valid request. Check whether you are using the parameters correctly.

**INVALID_DOCUMENT -7:** The selected document/documentID is not known to the document manager, try uploading the document first.

**NO_OPERATION_DATA -8:** No operation data has been provided for the webservice call, try setting the required parameters first.

**NO_DOCUMENT -9:** No document has been selected to execute the operation for.

**INVALID_HISTORY_DATA -10:** History data could not be found for the given document/documentID, try uploading the document first and check whether your webPDF server is running and reachable.,

**INVALID_WEBSERVICE_SESSION -11:** Creating a SOAP or REST session failed for the given parameters and server configuration. check whether your webPDF server is running and reachable.

**INVALID_URL -30:** The given URL (or URI) is not well-formed and does not point to a valid resource.

**HTTP_IO_ERROR -31:** An error has occurred, while processing your HTTP request.

**HTTPS_IO_ERROR -32:** An error has occurred, while processing your HTTPS request.

**HTTP_EMPTY_ENTITY -33:** The request failed unexpectedly. The server´s response is empty.

**HTTP_CUSTOM_ERROR -34:** The response is not as expected, it may contain an error description.

**UNKNOWN_HTTP_METHOD -35:** The used HTTP method is unknown. The currently supported HTTP methods are GET, PUT, POST and DELETE.

**SESSION_CREATE -36:** Executing the operation failed, a valid session could not be created.

**TO_XML_JSON -37:** A JSON structure could not be translated to valid XML/JSON.

**FORBIDDEN_TOKEN_REFRESH -40:** It is only allowed to refresh webPDF server SessionTokens in this way.

**WSDL_INVALID_FILE -50:** The server´s WSDL could not be downloaded, please check, if the server is running and accessible.

**WSDL_INVALID_URL -51:** The WSDL URL did not point to a valid resource, please check your server configuration and whether the webPDF server is running and accessible.

**SOAP_EXECUTION -52:** The server returned a webPDF error code for the executed SOAP operation, the exact server side failure cause should be contained.

**REST_EXECUTION -53:** The server returned a webPDF error code for the executed REST operation, the exact server side failure cause should be contained.
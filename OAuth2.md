Additionally to (or instead of) a user based authentication your webPDF server may accept [OAuth2 authorization tokens](https://portal.webpdf.de/webPDF/help/doc/en/server/server_security/server_security_oauth2.html) to establish the permissions of your session.

Such a token may be requested from an authorization provider (currently the webPDF server supports [Azure AD](https://portal.webpdf.de/webPDF/help/doc/en/server/server_security/server_security_oauth2/server_security_oauth2_azure_ad.html) and [Auth0](https://portal.webpdf.de/webPDF/help/doc/en/server/server_security/server_security_oauth2/server_security_oauth2_auth0.html)) and may be set as the credentials of your session (As a Bearer Authorization header).

### REST - Azure AD - using the [msal4j](https://mvnrepository.com/artifact/com.microsoft.azure/msal4j) library


### REST - Auth0 - using the [auth0](https://mvnrepository.com/artifact/com.auth0/auth0) library


### SOAP - Azure AD - using the [msal4j](https://mvnrepository.com/artifact/com.microsoft.azure/msal4j) library


### SOAP - Auth0 - using the [auth0](https://mvnrepository.com/artifact/com.auth0/auth0) library

<Work in progress>
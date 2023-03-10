Additionally to (or instead of) a user based authentication, your webPDF server may accept [OAuth2 authorization tokens](https://portal.webpdf.de/webPDF/help/doc/en/server/server_security/server_security_oauth2.html) to establish the permissions of your session.

Such a token may be requested from an authorization provider (currently the webPDF server supports [Azure AD](https://portal.webpdf.de/webPDF/help/doc/en/server/server_security/server_security_oauth2/server_security_oauth2_azure_ad.html) and [Auth0](https://portal.webpdf.de/webPDF/help/doc/en/server/server_security/server_security_oauth2/server_security_oauth2_auth0.html)) and may be set as the credentials of your session.

### REST - Azure AD - using the [msal4j](https://mvnrepository.com/artifact/com.microsoft.azure/msal4j) library
```java
// ...
try (RestSession<RestDocument> session = SessionFactory.createInstance(sessionContext,
   // An implementation of "OAuth2Provider" is used to provide an access token:
   (azureSession) -> {
      // Request an access token from the Azure authorization provider:
      ConfidentialClientApplication app = null;
      try {
         app = ConfidentialClientApplication.builder(
            "The ID of the client to authorize",
            ClientCredentialFactory.createFromSecret("The client secret")
         )
         .authority("URL of the authority to request authorization from.")
         .build();
      } catch (MalformedURLException ex) {
         // Occurring exceptions can and should be wrapped as AuthResultExceptions. 
         throw new AuthResultException(ex);
      }
      ClientCredentialParameters clientCredentialParam = ClientCredentialParameters.builder(
         Collections.singleton("The scope to claim authorization for.")
      ).build();
      CompletableFuture<IAuthenticationResult> future = app.acquireToken(clientCredentialParam);
      try {
         IAuthenticationResult authenticationResult = future.get();
         // Create and return the OAuth2 access Token.
         return new OAuth2Token(authenticationResult.accessToken());
      } catch (InterruptedException | ExecutionException ex) {
         // Occurring exceptions can and should be wrapped as AuthResultExceptions.
         throw new AuthResultException(ex);
      }
   })) {
   // ...
}
```

### REST - Auth0 - using the [auth0](https://mvnrepository.com/artifact/com.auth0/auth0) library
```java
try (RestSession<RestDocument> session = SessionFactory.createInstance(
     WebServiceProtocol.REST,
     new URL("http://localhost:8080/webPDF")
)) {
   // For a Rest Session the OAuth2 token is set during login.
   // If you already have such a token, you can provide it here,
   // otherwise you may define a token provider:
   session.login(
      // Implement the Auth0 TokenProvider
      () -> {
         // Request an access token from the Auth0 authorization provider:
         AuthAPI auth = new AuthAPI(
            "URL of the authority to request authorization from.",
            "The ID of the client to authorize",
            "The client secret"
         );
         TokenRequest tokenRequest = auth.requestToken("The Audience to aquire the token for.");
         // Create and return the webPDF wsclient access Token.
         return new OAuthToken(tokenRequest.execute().getAccessToken());
      }
   );
   ...
} catch (ResultException e) {
   ...
}
```

### SOAP - Azure AD - using the [msal4j](https://mvnrepository.com/artifact/com.microsoft.azure/msal4j) library
```java
try (SoapSession<SoapDocument> session = SessionFactory.createInstance(
     WebServiceProtocol.SOAP,
     new URL("http://localhost:8080/webPDF")
)) {
   // Similar to user-password credentials the OAuth2 token is set as the credentials of a SOAP session.
   // If you already have such a token, you can provide it here,
   // otherwise you may define a token provider:
   session.setCredentials(
      // Implement the Azure TokenProvider
      () -> {
         // Request an access token from the Azure authorization provider:
         ConfidentialClientApplication app = ConfidentialClientApplication.builder(
            "The ID of the client to authorize",
            ClientCredentialFactory.createFromSecret("The client secret")
         )
            .authority("URL of the authority to request authorization from.")
            .build();
         ClientCredentialParameters clientCredentialParam = ClientCredentialParameters.builder(
            Collections.singleton("The scope to claim authorization for.")
         ).build();
         CompletableFuture<IAuthenticationResult> future = app.acquireToken(clientCredentialParam);
         IAuthenticationResult authenticationResult = future.get());
         // Create and return the webPDF wsclient access Token.
         return new OAuthToken(authenticationResult.accessToken());
      }
   );
   ...
} catch (ResultException e) {
   ...
}
```

### SOAP - Auth0 - using the [auth0](https://mvnrepository.com/artifact/com.auth0/auth0) library
```java
try (SoapSession<SoapDocument> session = SessionFactory.createInstance(
     WebServiceProtocol.SOAP,
     new URL("http://localhost:8080/webPDF")
)) {
   // Similar to user-password credentials the OAuth2 token is set as the credentials of a SOAP session.
   // If you already have such a token, you can provide it here,
   // otherwise you may define a token provider:
   session.setCredentials(
      // Implement the Auth0 TokenProvider
      () -> {
         // Request an access token from the Auth0 authorization provider:
         AuthAPI auth = new AuthAPI(
            "URL of the authority to request authorization from.",
            "The ID of the client to authorize",
            "The client secret"
         );
         TokenRequest tokenRequest = auth.requestToken("The Audience to aquire the token for.");
         // Create and return the webPDF wsclient access Token.
         return new OAuthToken(tokenRequest.execute().getAccessToken());
      }
   );
   ...
} catch (ResultException e) {
   ...
}
```
The below exert helped to partial solidify my understanding of how jwt works
The following diagram shows how a JWT is obtained and used to access APIs or resources:

How does a JSON Web Token work

![](https://cdn2.auth0.com/docs/media/articles/api-auth/client-credentials-grant.png)

The application or client requests authorization to the authorization server. This is performed through one of the different authorization flows. For example, a typical OpenID Connect compliant web application will go through the /oauth/authorize endpoint using the authorization code flow.
When the authorization is granted, the authorization server returns an access token to the application.
The application uses the access token to access a protected resource (like an API).

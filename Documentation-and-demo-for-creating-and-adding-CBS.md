# API Framework Tutorial for Integrating with various CBS

## List of Available CBS
* Facebook
* Twitter
* Instagram
* Foursquare
* Citygrid
* Youtube
* Flickr
* Google
* Dropbox




## Admin Panel 

***

**username**: *dev*

**password**: *1234*

***


The easiest way to integrate new CBS for a developer is through the administration panel.
Currently it is shared amongst all developers,but it will be customised per user login.
[Admin Panel for handling CBS](https://demo2.openi-ict.eu/apiadmin/)
First one visits the socialapp tab, chooses to create a new application and then:

### Registering a new Application
1. Chooses the provider from the drop down list.
2. Creates a name for his application.
3. He fills the **client id** field with the App ID, or consumer key.
4. He then fills the **secret key** field with the API secret, client secret, or consumer secret.
5. He selects the domain/site/url that the application is going to be hosted at.
6. He saves the application.

### Registering a new User
1. Chooses the provider from the drop down list.
2. Chooses or creates a new user for the platform
3. Adds the id of the user for the specific platform.

### Registering a new Social Token for a User
1. Chooses the CBS registered application from the drop down list.
2. Chooses the specific user social account from the drop down list.
3. He fills the **social account** field with the “oauth_token” (OAuth1) or access token (OAuth2).
4. He then fills the **token secret** field with the “oauth_token_secret” (OAuth1) or refresh token (OAuth2).
5. He finally can choose to add an expiration date.



## Swagger Interface

[Social Application Swagger interface](https://demo2.openi-ict.eu/api-docs/?api_framework=true#!/Socialapp)

**Post Body**

`{
  "secret": "mysecret",
  "name": "mydummyfbapp",
  "client_id": "myid",
  "provider": "facebook"
}
`

**Response**

`{"client_id": "myid", "key": "", "name": "mydummyfbapp", "provider": "facebook", "resource_uri": "/v.04/Socialapp/1/", "secret": "mysecret"}
`

[Social Token Swagger interface](https://demo2.openi-ict.eu/api-docs/?api_framework=true#!/SocialToken)

[Social Account Swagger interface](https://demo2.openi-ict.eu/api-docs/?api_framework=true#!/SocialAccount)

### Retrieve all social APPs

[Get all registered CBS](https://demo2.openi-ict.eu/api-docs/?api_framework=true#!/Socialapp/socialappList)

### Retrieve all social Tokens

[Get all registered Tokens](https://demo2.openi-ict.eu/api-docs/?api_framework=true#!/SocialToken/socialtokenList)

### Retrieve all registered Users

[Get the list of registered users](https://demo2.openi-ict.eu/api-docs/?api_framework=true#!/SocialAccount/socialaccountList)

## Directly through the API


[Social Application API Reference](https://demo2.openi-ict.eu/v.04/Socialapp)

[Social Token API Reference](https://demo2.openi-ict.eu/v.04/SocialToken)

[Social Account API Reference](https://demo2.openi-ict.eu/v.04/SocialAccount/)

## Schemas

[Social Application API Schema](https://demo2.openi-ict.eu/v.04/Socialapp/schema)

[Social Token API Schema](https://demo2.openi-ict.eu/v.04/SocialToken/schema)

[Social Account API Schema](https://demo2.openi-ict.eu/v.04/SocialAccount//schema)
#Handy Functions

The PHPSaasWrapper comes with some handy functions, easy for extending the package for your own needs.

#Authentication

##authorize

If you have an API that you know requires authorization via OAuth, simply call the `authorize` method and pass through the key of the API.

```
return phpsaaswrapper()->authorize('github');
````

It will then do the authorization redirects and everything for you.

##needs_auth

Not sure if an API needs authentication? Use the `needs_auth` method to check.

````
return phpsaaswrapper()->needs_auth('github');
````

#index

Need to get all of the API's listed? Easy. Just call the `index()` method.

````
return phpsaaswrapper()->index();
````

#display_api_uses

To display the uses of a specific API in HTML tree format, call the `display_api_uses` method.

````
return phpsaaswrapper()->display_api_uses('cs50');
````
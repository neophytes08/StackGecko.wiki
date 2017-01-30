# **Black Neck**

# **GeckoRest Library**

A Javascript library for GeckoRest API. 

##**Features**

* Using POST, GET, DELETE and UPDATE methods.
* Using Pre-defined functions to create HTTP Requests.

## **Install**
* **Manual** : download latest from <a href="google.com">here</a>

`<script src="jquery(.min).js"></script> <!-- GeckoRest is dependent on Jquery library-->`
`<script src="geckorest.js"></script> `

## **Usage**
Initilize first the libarary by using this syntax:

GeckoRest.init('`<stackgecko_id>`');

After initilize the library, you can now use the following functions:

### REGISTER
code:
`GeckoREST.register(endpoint, email, password).then(function(response)){}).catch(function(error)){});`
### SIGNIN
code:
`GeckoREST.signin(endpoint, email, password).then(function(response)){}).catch(function(error)){});`

Signin function will response with 'id' and 'jwt' (jsonwebtoken). This jwt or access token will be the one to interact your apis as well as authentication in certain resource. Jwt will be stored in local storage as token. You can access it by using `window.localStorage.getItem('token')`.
### SIGNOUT
code:
`GeckoREST.signout()`

This function will remove the token from localStorage.
### GET
code:
`GeckoREST.list(endpoint, query, options).then(function(response)){}).catch(function(error)){});`
### GET BY ID
code:
`GeckoREST.fetch(endpoint, id, options).then(function(response)){}).catch(function(error)){});`
### CREATE
code:
`GeckoREST.create(endpoint, data, options).then(function(response)){}).catch(function(error)){});`
### UPDATE
code:
`GeckoREST.update(endpoint, id, data, options).then(function(response)){}).catch(function(error)){});`
### DELETE
code:
`GeckoREST.delete(endpoint, id).then(function(response)){}).catch(function(error)){});`


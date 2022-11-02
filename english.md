<p align="center">
  <h1 align="center" style="margin: 0 auto 0 auto;">Flask JWT library</h1>
  <h5 align="center" style="margin: 0 auto 0 auto;">Documentation_v1.0.0</h5>
</p>

Here you can find documentation in english and some description of the project.

This is a library for generate via API a JWT using first basic authentication to later generate the JWT and also you can use this library to validate the same JWT received. Basically this resume the way you generate the JWT token and how you process the same one.

<!-- Here the navbar -->

# Classes
Here you have the attributes that can be configured as part of the library to give more liberty or not about how to implement each class functionality.
Also I need to be clear that it is not necessary to impllement both classes in your API, you can use only one.
* `DecJwt`: Class to process the JWT. The attributes below can be used at the moment of the declaration of the object:
    * `token_as_attr`: With this attribute you can set the decoded token as an attribute, so you will have a dictionary with all claims inside the token accesible if you need some of the claims inside your API logic further, default is `False` so you should set in `True` if you want to make available the decoded claims of the token.

* `GenJwt`: Class to generate JWTs. The attributes below can be used at the moment of the declaration of the object:
    * `default_jwt_claims`: This is an attribute that by default is `True` in which to the JWT will be added the claims ***username*** and ***password*** in which will be stored the basic auth credentials used to authenticate the main endpoint. If `False` then these two claims will not be added to the JWT. Also this will happen only if the attribute below `registered_claims_only` is set to `False`.
    * `registered_claims_only`: This is an attribute that by default is `True` and this make available the vaidations to use only the standard claims in the generation of the JWT and also with this then default claims like ***username*** and ***password*** will not be added to the JWT, if you dont want this functionality then just put this attribute in `False` so you can add claims that are not part of the standard of the JWT.

# Decorators
Here are going to be the description about the decorators that you can use and configure in the project. Some of them are obligatory to be implemented so minimal functionality can be used and some others are not neccessary at all.

We are going to divide per class the decorators so you can know to which class belongs the decorator.

* `DecJwt`: Class to process the JWT
    1. `enc_dec_jwt_config`
        * Obligatory
        * Description: This decorator should be implemented with a function in which you should return a dictionary with the keys `key` and `algorithm`.
In the key "key" you should specify a secret phrase to decode the JWT. In the key "algorithm" you should write the algorithm to use to decode the JWT, this algorithms should be compatible with the pyjwt library.
    2. `get_user_roles`:
        * Not obligatory
        * Description: This decorator should be implementes with a function in which you should return a list/array of str content in which will be the roles of the user so with this we can verify if the user has the correcct role to access to the endpoint the user is trying to request. If this function is implemented should be added to the endpoints for example.
            * If you implement the class to generate the token inside the decortator to validate authentication you should add `roles=["role1", "role2"..."roleX"]`
            * If you implement the class to only validate access with JWT inside the decorator to validate authentication you should add `roles=["role1", "role2"..."roleX"]`
    3. `get_jwt_claims_to_verify`:
        * Not obligatory
        * Description: This decorator should be implemented only if you want to validate some specific claims inside the JWT, for sure theree should be at least one claim inside JWT, if not error will be raised.
    4. `login_required`:
        * Obligatory
        * Description: This decorator should be implemented to all endpoints that needs the JWT to authenticate to the respective endpoints. This decorator will do the authentication using all the decorators described above to finally pass and let the endpoints defined to the functionality that are supposed to do.

* `GenJwt`: Class to generate JWTs
    1. `enc_dec_jwt_config`
        * Obligatory
        * Description: This decorator should be implemented with a function in which you should return a dictionary with the keys `key` and `algorithm`.
In the key "key" you should specify a secret phrase to encode the JWT. In the key "algorithm" you should write the algorithm to use to encode the JWT, this algorithms should be compatible with the pyjwt library.
    2. `get_user_roles`:
        * Not obligatory
        * Description: This decorator should be implementes with a function in which you should return a list/array of str content in which will be the roles of the user so with this we can verify if the user has the correcct role to access to the endpoint the user is trying to request. If this function is implemented should be added to the endpoints for example.
            * If you implement the class to generate the token inside the decortator to validate authentication you should add `roles=["role1", "role2"..."roleX"]`
            * If you implement the class to only validate access with JWT inside the decorator to validate authentication you should add `roles=["role1", "role2"..."roleX"]`
    3. `get_basic_auth_credentials`:
        * Obligatory
        * Description: This decorator should be implemented in order to get the credentials per user, it can be whatever you want to implement to get these credentials to validate basic auth and the final result of this function using a decorator should be a dictionary with the keys `username` and `password` inside with the respective credentials of the user.
    4. `jwt_claims`: Here you can implement what you want in order to include all claims that should be inside the JWT to be generated, with you need only to take in consideration tha instance of the class that generates the token.
    5. `generate_jwt`:
        * Obligatory
        * Description: This is the main decorator, this should be above of the function in which is going to be all the logic of the endpoint to generate the token. This decorator validates using all the decorators explained above to validate everything and finally send the new token generated.

This is all the description for the decorators of all functionality that you can use as programmer, for examples please go to the navbar of this wiki and go to the `Examples` or `Ejemplos`
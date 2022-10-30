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
    * `default_jwt_claims`: This is an attribute that by default is `True` in which to the JWT will be added the claims ***username*** and ***password*** in which will be stored the basic auth credentials used to authenticate the main endpoint. If `False` then these two claims will not be added to the JWT.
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
    3. `get_jwt_claims_to_verify`:

* `GenJwt`: Class to generate JWTs
    1. `enc_dec_jwt_config`
        * Obligatory
        * Description: This decorator should be implemented with a function in which you should return a dictionary with the keys `key` and `algorithm`.
In the key "key" you should specify a secret phrase to encode the JWT. In the key "algorithm" you should write the algorithm to use to encode the JWT, this algorithms should be compatible with the pyjwt library.
    2. `get_user_roles`:
    3. `get_basic_auth_credentials`:
    4. `jwt_claims`
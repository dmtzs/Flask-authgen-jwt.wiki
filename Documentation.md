<p align="center">
  <h1 align="center" style="margin: 0 auto 0 auto;">Flask JWT library</h1>
  <h5 align="center" style="margin: 0 auto 0 auto;">Documentation_v1.0.0</h5>
</p>

Here you can find documentation in english and some description of the project.

This is a library for generate via API a JWT using first basic authentication to later generate the JWT and also you can use this library to validate the same JWT received. Basically this resume the way you generate the JWT token and how you process the same one.

<!-- Here the navbar -->

# Classes
Here you have the attributes that can be configured as part of the library to give more liberty or not about how to implement each class functionality
* `DecJwt`: Class to process the JWT
* `GenJwt`: Class to generate JWTs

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
    1. `enc_dec_jwt_config`: 
    2. `get_user_roles`:
    3. `get_basic_auth_credentials`:
    4. `jwt_claims`
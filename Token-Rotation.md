Authentication for the REST API is a two-step process. 

 1. Request a time-limited token from `/auth/request_token`. 
 2. Use this token to interact with the API.

The token is time-limited (at the time of writing, 60 minutes). So, your token expires after 60 minutes **or** when you request a new token.

## Authenticate-per-request

You could perform a token request before every API call. This works very well for applications that request data at a low frequency. 

Applications that update frequently should use another method of handling authentication to increase efficiency.

If you have multiple clients that request data from the API using the same integrator account, this may not work due to race conditions (e.g. your token was reset by another client before you could use it).

## Time-based auto renewal

You can request a new token periodically, based on the time of expiry which is also provided to you. You can then start using the new token when you receive it.

If you have a complex architecture that requires multiple clients to access the API, this method is most suited. You should store your token in a shared data storage (e.g. a key-value store or database) and refresh it periodically. 

## Self-healing

Another method is only requesting a new token _when you have to_. This means that your API calls should check if they receive a `401 Unauthorized` error, and refresh the token and retry the command.

This page describes how the system handles action requests.

An action is usually performed by a specific user or client. However, sometimes this could not be the case. Should this not be the case, it is persumed that no user or client is logged in. Maybe you already noticed that we have three states that we can be in:

1. The application is not authenticated at all
2. The application is authenticated with a client
3. The application is authenticated with a user

In each of these states the system has to determine which permissions should be at play when the application sends a request to perform an action. 

In the first case *public permissions* are assumed. Neither user nor client are logged in so there is noone to refer to. 

Obviously, in the second and third case the permissions of the client or user are assumed.
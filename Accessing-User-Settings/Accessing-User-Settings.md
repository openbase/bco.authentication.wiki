**TODO**: *Hier werden Funktionen erläutert, die es der Clientapplikation erlauben den Nutzer/Client zu manipulieren*

This page lists methods that return or change user account specific settings.

By changing we don't mean things like changing a user's username, email, address, etc. That is done within the [Registry](). We mean things like the user's ID, password, admin status, etc. Things that take effect on authentication and authorization.

In the following sections we always assume that some kind of user or client is logged in that is allowed to perform given action. In the beginning of each section we will shortly mention which permissions are necessary to perform given action.

Additionally all methods listed here are always performed on an instance of the SessionManager on the client side. For obtaining an instance remember:

    SessionManager sessionManager = SessionManager.getInstance();

## Check if a user has administrator permissions

> A user has to be logged in

    boolean isAdmin = sessionManager.isAdmin()

This method checks if the currently logged in user is an administrator or not. Note that you cannot check if a client is an administrator. Clients can never be administrators for security reasons.

## Change a user's password

> A user or an administrator has to be logged in

    sessionManager.changeCredentials(String id, String oldPassword, String newPassword)

This method allows a logged in user to change its own password. If you set `id = null` the id will be set automatically to the currently logged in user.
As an administrator you can also change the password of another user. For that, simply plug in the id of the user.  

## Appoint a user an admin (or the opposite way)

> An administrator has to be logged in

    sessionManager.setAdministrator(String id, boolean shouldBeAdministrator)

Appoints a regular user with `id` an administrator or revokes the status. That depends on the boolean `shouldBeAdministrator`. Note that an administrator cannot revoke its own rights. This ensures that there is always at least one administrator active in the whole system. Obiously, given user with `id` must exist.

## How does all of this work in detail? 

The following diagram shows how changing a user's password works in detail. Basically, this is also how all the other methods work in the background.

1. The `SessionManager` checks if the entity performing the request is logged in and forwards the request to the `AuthenticationController`
2. The `AuthenticationController` verifies that entity peforming the request has the necessary permissions
3. (In this case it also checks if the old password was correct)
4. Also, the `AuthenticationController` updates its internal representations of the user in its own credential store
5. It then returns the authenticator ticket that is necessary for keeping the user's session active

![](https://rawgithub.com/openbase/bco.authentication/master/wiki/Changing-User-Settings/sequence_change_credentials.svg)
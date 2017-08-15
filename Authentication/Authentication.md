*Note*: On this page a user and a client are both referenced to as a user. When we write about the client in specific, we will make that explicit.

Authentication allows a user to access the BCO system with permissions explicitly specified for the given user. However, a user must not be necessarily logged in to perform actions. Some actions, as specified by the system administrators, can be executed with so called *public permissions*. Such actions can be performed by anyone and not require a user to be logged in. More on that on the [authorization page](https://github.com/openbase/bco.authentication/wiki/Authorization).

# How to login a user

Logging in a user requires nothing more than calling an instance of the [SessionManager](https://github.com/openbase/bco.authentication/wiki/registration#the-sessionmanager) and subsequently calling one of two of it's login methods. Have a code example below:

	// retrieve the SessionManager
	SessionManager sessionManager = SessionManager.getInstance();

	// login a user
    sessionManager.login(username, password, keepLoggedIn);

    // or login a client
    sessionManager.login(clientname);

Where `keepLoggedIn` is a boolean that tells the system if the user wants to stay logged in during the current session. More on that later.

There is nothing more the application on the client's machine needs to do as soon as the user is logged in. The user can now perform actions that his permission configuration allow him to.

*Note*: Since a client and user can be logged in from the same application it is not necessary logging out a client prior to logging in a user, in the case of a client being already logged in on the machine. Logging out a client happens automatically when trying to login a user.

Following diagram illustrates what happens during the login process in the background.
![](https://rawgithub.com/openbase/bco.authentication/master/wiki/Authentication/sequence_login.svg)

Following diagram illustrates the login process and a subsequent request to performing an action on the system.
![](https://rawgithub.com/openbase/bco.authentication/master/wiki/Authentication/authentication_flowchart.svg)

Following diagram illustrates the Kerberos algorithm that is used to authenticate / login a user.
![](https://rawgithub.com/openbase/bco.authentication/master/wiki/Authentication/kerberos.svg)

# How to keep a user logged in over long time

Keeping a user logged in over time is preferential, but gives rise to a security issue. An *open connection* could be misused by a third party to perform unauthorized actions on the system. However, given the comfort of a user not having to input his user data again and again after longer period of inactivity, the implementation allows a user or client to login again automatically, once their session expired.

How does a session expire? We will not discuss the Kerberos authentication algorithm in detail in this wiki. You can look it up elsewhere, e.g. [here](https://en.wikipedia.org/wiki/Kerberos_(protocol)). However, during authorization every user gets a authentication ticket that he has to present to the server on every action he performs. It's like an Id-card in real life that you show to the authorities when they ask you to verify yourself. This ticket, however, has a validity period in which it is valid. Once the period expires, so the current time lies outside the ticket's validity period, the ticket cannot be used anymore and the user has to login again. The validity period is updated on every action. So as long as the user keeps performing actions in the specified period, his session does not expire. However, when the user didn't perform an action for a longer time period, the validity period expires and so does the user's session.

## Keep a user logged in

Keeping a user logged in in general is more risky than keeping a client logged in. Often a user has more sensible permissions on the system than a client. Due to this circumstance we implemented the option to keep the user logged in by his own choice during the login process. This option is set with the `keepLoggedIn` flag in `SessionManager.login(username, password, keepLoggedIn)`. If `keepLoggedIn` is specified as `true`, the `username` and `password` will be saved in session variables of the `SessionManager` and are not accessible from the outside of the class. Should the user's session expire the user will be automatically logged in again. **Note** that once the application is restarted, the session variables will be reset as well and the user will most definitely have to login manually again.

## Keep a client logged in

There's nothing for the client's application to do to keep a client logged in. This happens automatically by default.

Following diagram illustrates the relogging process.
![](https://rawgithub.com/openbase/bco.authentication/master/wiki/Authorization/sequence_action.svg)
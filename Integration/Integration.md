This page on integration will be rather short. It will give an overview of how this authantication module is working together with the whole lot of the BCO system. This page can be seen as an introductory to this module.

The following figure shows the communication patterns performed between this module and others. 

![](https://rawgithub.com/openbase/bco.authentication/master/wiki/Integration/architekturplan.svg)

The arrows indicate the direction communication takes places. The Authentication module basically communicates with the [Registry](), [DAL](), and any client application (in this case [BCozy]()). 

Lets start with the links seen on the bottom right. Those indicate requests from the client application that include [registering a user](./Registration), [logging in a user](./Authentication), and [accessing a user's settings](./Accessing-User-Settings). Headsup: basically, these are the only actions that you will perform with this module.

There is an important difference that you must understand when *accessing user settings*. By these settings we mean things like the user's id, password, and admin status. We don't mean other meta data like the user's username, email, address, and whatsoever. For changing such data you must access the `Registry` directly via the very top links from `BCozy` to the `Registry`. Changing those settings is not explained within the wiki of this module. Visit the [Registries' wiki]() for that. **Remember to send your Authentication Ticket within your request in this case**.

Now let's consider the links from `BCozy` to `DAL`. These links are used whenever you try to switch on a light bulb in your appartment or performing other similar [actions](). In this case the [SessionManager](https://github.com/openbase/bco.authentication/wiki/registration#the-sessionmanager) of this module is your best friend. Once you [logged in](./authentication#how-to-login-a-user) everything else (authentication, authorization) is done automatically in the background. You don't need to worry about that yourself anymore. 

Lastly consider the links from the `Registry` and `DAL` to our module. These links should not bother you as well. They are used to perform authentication on the server side. That is, whenever you [perform an action]() or try to [change entries in the Registry]() the first thing the `Registry` or `DAL` would do is to ask the `AuthenticationManager` if you are authenticated with a valid session. Your request to perform such an action will be permitted if your session is valid and if your user's permissions are fit. If not, you won't be able to perform such action and get returned an appropriate exception.

We hope this small introduction to the module helped you to get a rough overview and eases using it. We tried to hide the authentication and authorization process behind the curtains as much as possible. All you have to worry about is using the [SessionManager](https://github.com/openbase/bco.authentication/wiki/registration#the-sessionmanager) to [register a user](./Registration), [login a user](./Authentication), and [accessing a user's settings](./Accessing-User-Settings). 
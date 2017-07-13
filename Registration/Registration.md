The registration of a user is the first thing that is done on a client application after installing BCO in your home. It is necessary for the system to have at least one user to operate it. Registrating users is also done later in time when new users are added to the system. This can be done by any system administrator. This page will explain how this is done. But before that an important differentiation between users and clients must be amplified:

# Users and Clients

BCO serves the user's requests. For example, imagine a user wants to turn on a light bulb through the sytem. For this, he sends a request to BCO which in turn checks the user's permissions and turns on the light, if the user is allowed to perform this action. To BCO there is no difference between a user and a client, but the client-application side of the whole system differentiates between those two. 

Users are specified as physical users like you and me. We can log into the system and perform actions that we have the right permissions on. The permissions of a user are managed by the system administrators.
   
Among those users can also be clients that are identified as the hosts of client-side-software-applications, such as the machine running bcozy or bcomfy. For example, this can be a touch display hanging on a wall with which everybody can control your apartment with. A system administrator can give a client as many permissions as he can give a user, although this is not recommended, as normally everybody can control a client.

# The Registration Process

There are two methods that allow the system to register a new user:

1. register a user (in this case a system administrator) upon the first start of BCO
2. register a user after the first start of BCO

The first method is mandatory for the operation of the system. BCO cannot be controlled without a user. Thus, upon the first start of BCO, an initial user must be registered that is given administrator rights automatically. In other words: The first user ever created is automatically appointed a system administrator. Hurray - first come first serve.

The second method is applied whenever an administrator wants to add new users to the system. These can be his family, friends, flatmates, etc. Logically this method can only be applied when there already exists at least one administrator.

## Register a user upon the first start of BCO

### The `SessionManager`

Before explaining how the actual registration works, you need to know what a `SessionManager` is. It is a class that offers all kinds of methods that allow you to:

- register a user/client
- login and logout
- delete a user/client `*not yet implemented*`
- change a user's password
- appoint a user an administrator or do the opposite

**The `SessionManager` will not be instantiated by yourself.** You will have to call the method `getSessionManager()` of class `Units` in package `dal.remote.unit`. The `SessionManager` will help you keep your session variables, so you won't have to bother about that.

We mentioned before that when performing an action, like turning a light bulb on, a user must have the right permissions to do so. The `SessionManager` ensures that all necessary user information is transfered to BCO automatically so that authentication and authorization also happen automatically. To make this working, the overall system needs to have at least one registered user.

### Registration

When starting BCO for the first time it will periodically print out a session key in the terminal. This key is to be used for the registration of the first user. It ensures privacy as in encrypting the user's password during the registration process.

`*not yet implemented*`

To register the first user (in this case administrator), simply call

	// retrieve the SessionManager
    sessionManager = dal.remote.unit.Units.getSessionManager();
    
    // set teporary session key
    sessionManager.setSessionKey(sessionKey)

    // perform first registration
    sessionManager.firstRegistration(username, password);

This will register a user which is automatically appointed an administrator. The provided `username` and `password` are freely chosen by the person managing the client-application and are later on used to login as this very user. The `sessionKey` is the one that is displayed in the terminal upon starting BCO for the first time.

Now that there is an administrator in the system, you can register other users. For that, read the following chapter.

The following figure shows the creation of the first administrator:
![Sequence Diagram of First User Registration](https://rawgithub.com/openbase/bco.authentication/master/wiki/Registration/sequence_create_first_user.svg)

---

## Register a user after the first start of BCO

This can be done anytime if at least one administrator is registered in the system.

**A user or a client cannot register itself.** Either can only be registered by an administrator. In the case of user registration an administrator has to log in and access a formular where he can input both a username and a preliminary password for the user. Given that, a user can then log into the system and perform actions that he is permitted through his user specific permissions. The registration process of a user and a client slightly differ. How they differ is clarified in both the following sections.

### Registration of a user

As already mentioned above, an administrator has to log into the system and access some kind of formular to input the `username`, `password` and 'isAdmin' flag. While the first two inputs are self explanatory, the third `isAdmin` determines if the user should be appointed an administrator already. To then register the user through the system simply call the method `registerUser(username, password, isAdmin)` on your `SessionManager`-instance. The following code block should give a rough understanding of the procedure.

	// retrieve the SessionManager
	SessionManager sessionManager = dal.remote.unit.Units.getSessionManager();

	// login the administrator
    sessionManager.login(adminname, adminPassword);

    // register the user
    sessionManager.registerUser(username, userPassword, isAdmin);

The registration of a user can be performed by any administrator on any client-application offering a suitable GUI. Upon registration, the user's password is hashed and sent to the server while being encrypted within the administrator's session to make sure no third party can listen and acquire the user's password. The server then saves the client's `username` and `password hash` in it's server credential store. Saving the `username` and `password hash` on the client-application side is left to the application, because saving techniques differ across different platforms (Android, Linux, iOS, etc).

### Registration of a client

The registration of a client has to be performed on the client that is to be registered. I.e. the administrator has to be logged in on the machine running the client-application. This is because upon registration a `private/public key pair` is automatically generated by the client. The `private key` is saved on the client-application's credential store along the `clientname`. The `public key` is sent to the server which then saves it in the server's credential store along the `clientname`. The client name is also manually chosen by the administrator. The following code block should give a rough understanding of the procedure.

    // --- on the client's machine that is to be registered ---

	// retrieve the SessionManager
	SessionManager sessionManager = dal.remote.unit.Units.getSessionManager();

	// login the administrator
    sessionManager.login(adminname, adminPassword);

    // register the user
    sessionManager.registerClient(clientname);

Note that you don't provide a password for the client. This is because for communication between a client and the server we use private/public key pair encryption.

The following figure shows the creation a user or client:
![Sequence Diagram of User Registration](https://rawgithub.com/openbase/bco.authentication/master/wiki/Registration/sequence_create_user.svg)
[[Registration/sequence_create_user.svg|Sequence Diagram of User Registration]]

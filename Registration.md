**TODO**: *Hier werden die verschiedenen Möglichkeiten zur Registrierung beschrieben.*

# Registration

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
- delete a user/client ***TODO**:not yet*
- change a user's password
- appoint a user an administrator or do the opposite

**The `SessionManager` will not be instantiated by yourself.** You will have to call the method `getSessionManager()` of class `Units` in package `dal.remote.unit`. The `SessionManager` will help you keep your session variables, so you won't have to bother about that.

We mentioned before that when performing an action, like turning a light bulb on, a user must have the right permissions to do so. The `SessionManager` ensures that all necessary user information is transfered to BCO automatically so that authentication and authorization also happen automatically. To make this working, the overall system needs to have at least one registered user.

### Registration

When starting BCO for the first time it will periodically print out a secret key in the terminal. This key is to be used for the registration of the first user. It ensures privacy as in encrypting the user's password during the registration process.

To register the first user (in this case administrator), simply call

    sessionManager = dal.remote.unit.Units.getSessionManager();
    sessionManager.firstRegistration(username, password, secretKey);

This will register a user which is automatically appointed an administrator. The provided `username` and `password` are freely chosen by the person managing the client-application and are later on used to login as this very user. The `secretKey` is the one that is displayed in the terminal upon starting BCO for the first time.

Now that there is an administrator in the system, you can register other users. For that, read the following chapter.

---

## Register a user after the first start of BCO

This can be done anytime if at least one administrator is registered in the system.

















## Create the first user (after installation)
![](wiki/registration/sequence_create_first_user.svg)

## User creation (by an admin)
![](https://raw.github.com/openbase/bco.authentication/master/wiki/registration/sequence_create_user.svg)
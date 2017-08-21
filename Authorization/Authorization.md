This page describes how the system handles action requests.

An action is usually performed by a specific user or client. However, sometimes this is not the case. Then it is persumed that no user or client is logged in. Maybe you already noticed that we have three states that we can be in:

1. The application is not authenticated at all
2. The application is authenticated with a client
3. The application is authenticated with a user

In each of these states the system has to determine which permissions should be at play when the application sends a request to perform an action. 

In the first case *public permissions* are assumed. Neither user nor client are logged in so there is noone to refer to. 

Obviously, in the second and third case the permissions of the client or user are assumed.

However, if both a client and a user are logged in on the same machine, both their permissions are checked. Should one entity not have permissions to perform a specific action, but the other entity has the necessary permissions, then the action can be executed. If neither entity has necessary permissions, the action is not performed and an exception is returned.


TODO: Integrate this into wiki properly

Aktueller Stand:
* Read: Status sehen (nachdem ich weiß, dass die Unit existiert) (Im Prinzip, aber nicht implementiert)
* Write: Schalten
* Access: Darf ich sehen, dass diese Unit existiert?

Gewollter Stand:
* Read: Darf ich sehen, dass diese Unit existiert?
* Write: Eigenschaften ändern
* Access: Schalten

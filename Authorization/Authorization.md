This page describes how the system handles action requests.

# Performing an action

An action is usually performed by a specific user or client. However, sometimes this is not the case. Then it is persumed that no user or client is logged in. Maybe you already noticed that we have three states that we can be in:

1. The application is not authenticated at all
2. The application is authenticated with a client
3. The application is authenticated with a user

In each of these states the system has to determine which permissions should be at play when the application sends a request to perform an action. 

In the first case *public permissions* are assumed. Neither user nor client are logged in so there is noone to refer to. 

Obviously, in the second and third case the permissions of the client or user are assumed.

However, if both a client and a user are logged in on the same machine, both their permissions are checked. Should one entity not have permissions to perform a specific action, but the other entity has the necessary permissions, then the action can be executed. If neither entity has necessary permissions, the action is not performed and an exception is returned.

---

# Permissions in the back end

This section is not important for front-end developers, but rather important for back-end developers. It describes the differences of the read, write, and access permissions and their implications on the user's or client's actions.

The implications of the permissions are very similar to those of the standard Unix permissions with only very small deviations. 

## Read

The read permission allows the user or client to see if a unit exists at all. This implicates that if the user had no read access, then he would not be able to see the unit in the front-end application. If he had read access, he could see the unit and thus also see its status. Anyhow, given the write or access permissions would imply the user having read access automatically.

## Write

The write permission grants a user write access on a given unit. This means the user is allowed to change a unit's settings, such as the unit's name or accessibility. Write permissions do not imply automatic access permissions, however read permissions.

## Access

The access permissions grants the user the ability to use units. For example, with access permissions on a light bulb a user could switch it on and off. Access permissions do not imply automatic write permissions, however read permissions.

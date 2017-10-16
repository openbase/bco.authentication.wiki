This page describes what different permissions are for, whose users permissions are checked and how permissions for unit are evaluated indirectly.

# Permission types and their meaning

This section describes the differences of read, write, and access permissions and their implications on the user's or client's actions. The implications of the permissions are oriented towards and thus are very similar to those of the standard Unix permissions. 

## Read

Read permission allow the user or client to see if a unit exists and to read its configuration. This implicates that if a user has no read permission then he is not be able to see the unit in a front-end application. If he has read permission he can see the unit and therefore also see its status. If a user has write or access permission he should also have read permission.

## Write

Write permission grants a user write access on a given unit. This means the user is allowed to change the configuration of a unit like its label or accessibility. Having write permission does not imply automatic access permission.

## Access

Access permission grants the user the ability to use units. For example, with access permission for a light bulb a user can switch it on and off. Having access permission does not imply automatic write permission.


# Whose permissions are checked

There are four different cases:

1. The application is not authenticated as a client and no user is logged in
2. The application is not authenticated as a client and a user is logged in
3. The application is authenticated as a client and no user is logged in
4. The application is authenticated as a client and a user is logged in

In each of these states the system has to determine which permissions need to be checked when the application sends a request to perform an action. 

In the first case *other* permissions are assumed. This is because neither a user nor a client are logged in so there is none to refer to. *Other* permissions are specifically set for this case.

Obviously, in the second and third case the permissions of the client or the user are assumed.

In the fourth case if both a client and a user are logged in, both their permissions are checked. This means that its enough if either the user or the client has permissions to perform the action. Only if neither has necessary permissions the execution of the action is refused.

# Indirect Permissions

If a system provides a lot of units it can be a tedious task to set the permissions for every unit individually.
Therefore it is possible to leave the permission configuration of a unit empty. Whenever an action should be performed and the according unit does not have a permission configuration the permission configuration is evaluated indirectly. This is done by using the location hierarchy of the BCO system. If the unit does not have a permission configuration the permission configuration of the location where the unit is placed is used. If again the location does not provide a permission configuration its parent location is checked. Thus for a working system only the root location needs to have a permission configuration. Furthermore this makes it easy to define permissions for a whole room.
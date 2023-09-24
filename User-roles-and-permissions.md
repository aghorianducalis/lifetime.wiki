## Package

We are utilizing a `spatie/laravel-permission` package that provides role and permission management.
<br>
Documantation: https://spatie.be/docs/laravel-permission/v5/basic-usage/basic-usage 

## Flow

A role has a set of permissions associated with it.

Every action is authorized through a permission (via role).

Roles and permissions are seeded into the database using seeder and/or a specific command. Their values are hardcoded.

When the values are updated, a command is executed.

There are no routes available for creating, editing, or deleting roles and permissions.

When creating a user, a role is assigned to them. In the `UserService::create()` method, the passed role is determined by the $data parameter, defaulting to 'user'.

There are two roles: admin and user.

### Admin
Has access to routes related to users. For example, the admin can see a list of all users.
<br>
Does not have access to create, edit, or delete events, resources, etc.

### User

Utilizes the system and can access routes for creating events, locations, resource types, and resources.
<br>
Has access only to their own information. For instance, the list of events for a user is limited to their own events using appropriate filtering.
<br>
Can edit and delete only their own events.
<br>
When a user creates an event, the event is linked to that specific user.
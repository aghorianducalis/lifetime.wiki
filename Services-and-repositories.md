
* Repositories only perform actions on corresponding entity. That means not related entities. I.e. EventRepository::delete() removes only Event. Related Coordinate, Resource are removed in their own repositories. Appropriate calls are done within service.
* Services do not contain the auth logic. They act on User like abstract User. Authenticated User is retrieved on higher level (i. e. in controller or command). For example, controller gets the auth User and pass it as a parameter into the service.

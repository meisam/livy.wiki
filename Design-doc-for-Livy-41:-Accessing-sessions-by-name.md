# Abstract
This document outlines the design of adding support for accessing sessions by name.


#JIRA Ticket
https://issues.cloudera.org/browse/LIVY-41

# Accessing sessions by name
the rest path to an interactive session is `/sessions/{sessionId}`, and to a batch session is `/batches/{sessionId}`. Livy-41 proposes to provide ``/sessions/{sessionName}` and `/batches/{sessionName}` as alternative ways to access sessions.

Livy-41 would not disturb any of the existing REST endpoints, meaning Livy users can access Livy the same way they did before Livy-41. It only adds a new feature that will remains transparent to the users unless they decide to use it. So the disruption in the scrips/apps/programs that build on top of Livy should be zero or minimal.

Users will specify `sessionName` when they create a new session. If the session name is not a valid name, the request to create the session will be rejected, otherwise, the request will be accepted.

# How to validate session names
Two kind of name conflicts can rise from assigning names to sessions.
* The name for a new session name conflicts with the name assigned to an existing session. The resolution in this case is to reject the request to create the new session
* The name for a new session conflicts with the domain of all possible auto-generated session IDs. (e.g. when the user wants to assign a name such as '1001' or '888888888' to a session). The resolution in this case is to reject requests that are asking for a such a session name. Currently session IDs are integer values, so the resolution is to reject sessions names that can be cast to an integer (or long?) value.

# Alternatives Designs
instead of using `/sessions/` and `/batches/` to access session by both name and ID, we can dedicate a new REST endpoint for accessing sessions by name. For example we can keep /sessions/{sessionId}` and `/batches/{sessionId}` as they are and have two new endpoint /sessions-by-name/{sessionName}` and `/batches-by-name/{sessionName}` to access sessions by their names.
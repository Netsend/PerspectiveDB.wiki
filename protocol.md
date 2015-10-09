# Protocol

Each _db process_ gets a perspective configuration. This consists of connections to initiate, connections to receive. And for each connection a set of credentials, import- and export hooks, filters and hide parameters.

A db process will initiate a connection by sending an auth request. The peer will either disconnect or approve the connection by sending a requested offset as well (which is false if no data is expected). After these initial messages are sent in both ways, each direction can decide to start sending BSON data at the requested offset.

*auth request*
* username
* password
* name
* url
* offset

*auth response*
* [start] {Boolean|String}  auth request is accepted and indicates whether or not there is an interest in data at the remote as well:
  * *false*  remote has no interest in data itself
  * *true*  remote is interested in data from the start
  * *string version*  remote is interested in data starting at the given version


An auth response must be followed by a serie BSON data starting at the requested offset or the beginning if no offset is given.
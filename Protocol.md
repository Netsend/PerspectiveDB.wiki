Each _db process_ gets a perspective configuration. This consists of connections to initiate, connections to receive. And for each connection a set of credentials, import- and export hooks, filters and hide parameters.

A db process will initiate a connection by sending an auth request. The peer will either disapprove by disconnecting or approve by responding with a data request intent. After these initial messages are sent in both ways, each direction can decide to start sending BSON data.

*auth request*
* username {String}
* password {String}
* name {String}  name of the perspective to connect to (local handler)
* [url] {String}  defaults to tcp://127.0.0.1:2344
* [offset] {String}

An auth request will be either disconnected or followed up by an auth response.

*auth response*
* [start] {Boolean|String}  auth request is accepted and indicates whether or not there is an interest in data at the remote as well:
  * *false*  remote has no interest in data itself
  * *true*  remote is interested in data from the start
  * *string version*  remote is interested in data starting at the given version


An auth response must be followed by a series of BSON data starting at the requested offset or the beginning if no offset is given.
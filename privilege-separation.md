**Goal**

Mitigate exploitation of any bugs in the [bundled C/C++](https://github.com/joyent/node/tree/master/deps) code that ships with NodeJS and can be reached over the network (V8, libuv, OpenSSL etc.).

**How**

Principle of least privilege, split privileges between system processes:
* chroot to /var/empty
* drop to a system account that is only used for one specific type of process/privilege
* make sure any other environmental leaks are closed like open file descriptors etc.
* limit the remote attack vector to a single unnamed pipe (the IPC channel with the privileged parent)
* further reduce the attack surface by utilizing an extremely simple authentication protocol:
  * use a simple, easy to parse and bounds check "auth" packet (max 1024 bytes)
  * accept exactly one auth packet per connection
  * disconnect if peer does not adhere to strict protocol checks
  * disconnect if credentials are invalid
  * require only two states per connection, either "authenticated" or "to-authenticate"

**Design**

PersDB is split into three different type of processes, each with it's own set of privileges:
* privileged (master)
  * read password database
  * fork unprivileged and db privileged children
  * authenticate and authorize clients coming in via the unprivileged child
* unprivileged ([preauth](https://github.com/Netsend/persdb/blob/privsep/lib/preauth_exec.js))
  * handle incoming connections (local TCP, WebSocket tls)
  * handle auth requests (parse incoming data as a line-separated JSON stream)
  * pass auth requests to the privileged parent for verification
* db privilege (db)
  * write to local database
  * send requested data as BSON over authenticated incoming connections
  * send auth request to configured remotes over ssh, local tcp or WebSocket tls

![flow chart](https://www.netsend.nl/persdb_flow_chart.svg)

The privileged process is started as root. It spawns db children and an unprivileged child to handle incoming connections. Once all this is done the privileged process [chroots](https://www.npmjs.org/package/chroot) itself and drops privileges to the configured user and group. An IPC channel is kept open during the whole lifetime of the process to each spawned process. Each spawned process chroots and drops privileges right after all needed modules are included.

The privileged process uses it's IPC channel with the unprivileged connection handler to get new [auth requests](https://github.com/Netsend/persdb/blob/privsep/lib/auth_request.js) and connections. The privileged process does the verification (bcrypt) and if successful it passes a [push request](https://github.com/Netsend/persdb/blob/privsep/lib/push_request.js) and the connection to the accompanying db privileged process using it's IPC channel. The db privileged process can then start sending it's data over the received connection.

This mitigates:
* Remote exploits of bugs in V8, libuv, OpenSSL and other bundled C/C++ code that comes with NodeJS. The code that is reachable over the network is decoupled and chrooted and can only communicate with a privileged parent via a socketpair. Only a strictly typed single JSON object is accepted as input on this channel which makes it easy to parse, put bounds checks in place, and disconnect early if invalid.
* Escalation of the unprivileged process reading or writing to any database, since it has no database connection.
* db privileged process reading anything other then it's own database
* Both the privileged process and the unprivileged process can be chrooted to `/var/empty`. db privileged processes are chrooted to the location of the LevelDB.

**TODO**

* better handle DoS of preauth process (maybe spawn one preauth per connection)
* determine if different node processes running under the same user can read each others memory

**Discussion**

https://groups.google.com/forum/#!topic/nodejs/6PDd8xU89xA


***

Inspired by OpenSSH privilege separation: http://www.citi.umich.edu/u/provos/papers/privsep.pdf
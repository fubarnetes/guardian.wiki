# Runtime model

## Scope

_Guardian_ manages the lifetime of **non-persistent** jails. In scope for **Guardian** is:
* **jail setup** via [libjail-rs]
* in-jail **process spawning** and **process supervision**
* **hooks**:
  * _pre-create_ in host context
  * _post-create_ in host context
  * _post-create_ in jail context
  * _post-shutdown_ in host context

### Hooks
For convenience, pre-defined hook implementations shall be provided for:
   * **network** setup and teardown
   * **filesystem** setup and teardown

Hooks provide a flexible framework to implement things such as jail restart, by implementing a _post-shutdown_ hook that starts a new jail.

## State
Contrary to [libjail-rs], _guardian_ is **stateful**.
_Guardian_ keeps the following state:
* the `jid`'s of _guardian_-managed jails.
* the `pid`'s of processes spawned within jails.
* the **hooks** registered for each jail

# Interfaces

## Daemon
During of the first _guardian_ managed-jail, guardian starts a **daemon** that keeps state and waits on jail processes using [waitid(2)] with `P_JAILID`. This daemon opens a **domain socket** for communication. Further interaction happens via this socket.

_Guardian_ provides the following client interfaces for this daemon:

## Library

## Executable

## REST API
There shall be a daemon providing a REST API to interact with jails.
* Hooks can be added as webhooks

[libjail-rs]: https://github.com/fubarnetes/libjail-rs
[waitid(2)]: https://www.freebsd.org/cgi/man.cgi?query=waitid&manpath=FreeBSD+12.0-RELEASE+and+Ports
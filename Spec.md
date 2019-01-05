# Runtime model

## Scope

_Guardian_ manages the lifetime of **non-persistent** jails. In scope for **Guardian** is:
* **jail setup** via [libjail-rs]
* in-jail **process spawning** and **process supervision**
* **hooks**

### State Machine
![state machine](https://raw.githubusercontent.com/fubarnetes/guardian/master/docs/state_machine.svg)

The lifetime of a Jail is modelled using the following state machine:
* `configured`: `pre-create` hooks are called, then
  * if successful, start jail with `persist` option and transition to `-> created`
  * if any hook failed, transition to `-> destroyed`
* `created`: `post-create` hooks are called, then
  * if all hooks are successful, drop the `persist flag` and transition to -> `running`
  * if any hook failed, transition to `-> destroyed`
* `running`: wait on all processes in the Jail, then transition to `-> terminated`
* `terminated`: `post-terminate` hooks are called, then transition to `-> destroyed`
* `destroyed`

### Hooks
Hooks provide a flexible framework to implement things such as jail restart, by implementing a `post-shutdown` hook that starts a new jail.

#### Synopsis
The following hooks shall be provided:
  * `pre-create(stopped_jail)` in host context.
  * `post-create-host(started_jail)` in host context
  * `post-create-jail()` in jail context
  * `post-shutdown()` in host context

The `pre-create` and `post-create-host` hooks are called with a reference to the jail and may operate on it.

#### Pre-defined Hooks
For convenience, pre-defined hook implementations shall be provided for:
   * **network** setup and teardown
   * **filesystem** setup and teardown
   * **executing** a process inside the jail context
   * **jail restart** by defining a post-shutdown hook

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
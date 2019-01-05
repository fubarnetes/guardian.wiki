# Runtime model

## Scope

_Guardian_ manages the lifetime of **non-persistent** jails. In scope for **Guardian** is:
* **jail setup** via [libjail-rs]
* in-jail **process spawning** and **process supervision**
* **hooks**

### State Machine
![state machine](https://raw.githubusercontent.com/fubarnetes/guardian/master/docs/state_machine.svg)

### Hooks
Hooks provide a flexible framework to implement things such as jail restart, by implementing a `post-shutdown` hook that starts a new jail.

#### Synopsis
The following hooks shall be provided:
  * `pre-create(stopped_jail)` in host context.
  * `post-create-host(started_jail)` in host context
  * `post-create-jail()` in jail context
  * `post-terminate()` in host context
  * `failed()` in host context

The `pre-create` and `post-create-host` hooks are called with a reference to the jail and may operate on it.
There shall be a daemon providing a REST API to interact with jails, while allowing only hooks via the webhook executor.
#### Hook executors
   * **command executor** execute arbitrary commands (_potentially dangerous when setup by unprivileged users_)
   * **dyld caller**: call a callback from a dynamically loaded shared object (_potentially dangerous when setup by unprivileged users_)
   * **jailed command executor** execute arbitrary commands in the jail with a sanitized environment.
   * **webhook notifier**: call a webhook 

#### Pre-defined Hooks
For convenience, pre-defined hook implementations shall be provided for:
   * **network** setup and teardown hooks
   * **filesystem** setup and teardown hooks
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
There shall be a daemon providing a REST API to interact with jails, while allowing only hooks via the webhook executor.

# Security considerations.

The daemon has to run as `root` to spawn jails. **Hooks may run as `root` in the host context.**
Communication via the domain socket may therefore allow code execution as `root` and therefore allow privilege escalation. Therefore domain socket *must* be owned by `root` and have `600` permissions by default.

The REST API server runs shall run as an unprivileged user, and in a dedicated group. In this case, the unix domain socket's permissions should be changed to `660` in the service startup script. The group the REST API server runs is therefore equivalent to `wheel`.
The REST API server shall not allow any hooks that execute user-provided code as `root`.

[libjail-rs]: https://github.com/fubarnetes/libjail-rs
[waitid(2)]: https://www.freebsd.org/cgi/man.cgi?query=waitid&manpath=FreeBSD+12.0-RELEASE+and+Ports
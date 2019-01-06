# Scope

_Guardian_ manages the lifetime of **non-persistent** jails. In scope for **Guardian** is:
* **jail setup** via [libjail-rs]
* in-jail **process spawning** and **process supervision**
* **hooks**

# Runtime model

## Daemon
During of the first _guardian_ managed-jail, guardian starts a **daemon** that keeps state and waits on jail processes using [waitid(2)] with `P_JAILID`. This daemon opens a **domain socket** for communication. Further interaction happens via this socket.

## State Machine
The lifetime of a single jail is shown in the following state diagram:
![state machine](https://raw.githubusercontent.com/fubarnetes/guardian/master/docs/state_machine.svg)

## Events and Hooks
Hooks provide a flexible framework to implement actions to be taken throughout the lifecycle of a jail. The per-jail *guardian* runtime configuration includes an ordered lists of hooks for each event. Hooks are called in the order they are listed in this configuration.

Within the execution context of a hook, the jail state may be introspected and manipulated. This includes, but is not limited to adding or removing other hooks by altering the per-jail configuration. Before entering the execution context of a hook, the hook is removed from the configuration. This ensures backward jumps are not possible, and together with the noncyclicity of the state machine ensure there are no loops.

> **FIXME**: Is hook removal really necessary? find use cases.
>
> **CONCERN**: Should a task be able to add further tasks to the currently running event?
> Consider the following configuration:
> ```yaml
> hooks:
>   pre-create:
>     - command: foo
>     - command: bar
> ```
> During the execution of `foo`, it prepends itself to the `pre-create` event.
> Hence, `bar` will never execute, and we are in an endless loop.
> Possible solutions:
> * limit the maximum number of tasks executed per event (bad idea)
> * refuse adding tasks to the currently executing event

Hooks consist of:
  * The hooked [event](https://github.com/fubarnetes/guardian/wiki/Spec#events)
  * A hook [executor]()
  * additional parameters for the executor

### Events
The following events shall be hookable:
  * `pre-create(stopped_jail)` in host context.
  * `post-create-host(started_jail)` in host context
  * `post-create-jail()` in jail context
  * `post-terminate()` in host context
  * `failed()` in host context

### Hook executors
The following base executors shall be provided:
   * **[webhook notifier]**: call a webhook
   * **[command executor]** execute arbitrary commands (_potentially dangerous when setup by unprivileged users_)
   * **jailed command executor** execute arbitrary commands in the jail with a sanitized environment.

The following base executors may be provided:
   * **lua executor**: run a lua script
   * **python executor** run a python script
   * **dyld caller**: call a callback from a dynamically loaded shared object (_potentially dangerous when setup by unprivileged users_)

Hook executors may be marked as `safe`. Hook executors marked as `safe` may only add hooks with `safe` exececutors to the jail, but may not mark other hook executors as `safe`. The `safe`ness of base executors cannot be changed. Hook executors not marked `safe` are `privileged`.

Additional executors may be defined globally for all future spawned jails via the daemon domain socket or locally within the lifetime of a jail by privileged executors. This is a privileged operation, and may not be performed by `safe` executors. This happens through **promotion** of an executor with additional arguments. Promotion semantics for each executor are described in the specification of the respective base executor.

### Pre-defined Hooks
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

_Guardian_ provides the following client interfaces for the daemon:

## Library

## Executable

## REST API
There shall be a daemon providing a REST API to interact with jails, while allowing only hooks via the webhook executor.

# Example

**Note**: messages are YAML here, but could be anything. The format isn't specified yet.


## Start message
```yaml
start:
- config:
    path: /path/to/root
    key: value
  hooks:
    pre_create:
      - command: /bin/mount_filesystems.sh
      - command: /bin/setup_network.sh
    post_create_host:
      - webhook: https://example.com/webhooks/created
    post_create_jail:
      - jailed_command: /sbin/init/
    post_terminate:
      - webhook: https://example.com/webhooks/created
      - command: /bin/teardown_jails.sh
      - command: /bin/teardown_network.sh
```

# Security considerations.

The daemon has to run as `root` to spawn jails. **Hooks may run as `root` in the host context.**
Communication via the domain socket may therefore allow code execution as `root` and therefore allow privilege escalation. Therefore domain socket *must* be owned by `root` and have `600` permissions by default.

The REST API server runs shall run as an unprivileged user, and in a dedicated group. In this case, the unix domain socket's permissions should be changed to `660` in the service startup script. The group the REST API server runs is therefore equivalent to `wheel`.
The REST API server shall not allow any hooks that execute user-provided code as `root`.

[command executor]: https://github.com/fubarnetes/guardian/wiki/CommandExecutor
[webhook notifier]: https://github.com/fubarnetes/guardian/wiki/WebhookExecutor
[libjail-rs]: https://github.com/fubarnetes/libjail-rs
[waitid(2)]: https://www.freebsd.org/cgi/man.cgi?query=waitid&manpath=FreeBSD+12.0-RELEASE+and+Ports
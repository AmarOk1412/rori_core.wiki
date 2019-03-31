When a client communicate to **RORI**, the interaction related to this communication has an attribute called `datatype`.

This attribute allow clients to behaves differently when handling the interaction's body. For example, imagine an IRC bot which uses **RORI** and defines a `/register xxx` command. Because `/register` is already used by **RORI** to register users, we can't do that, unless we used datatypes. Indeed, the bot can:

1. Use `rori/command` datatype for registering a **RORI** user.
2. Use `text/plain` to trigger the module answering to the `/register` for the bot.

# Implementation

This feature is already available in the `ring-daemon`. Indeed, a datatype and the body is given to the `sendTextMessage`'s method (for now, this doesn't work without https://gerrit-ring.savoirfairelinux.com/#/c/9320/).

# Current used datatypes

## `rori/command`

For **RORI** modules. Support following entries:
+ `/bridgify` Turn a device into a bridge
+ `/register <username>` for registering a user
+ `/unregister` for unregistering a user
+ `/add_device <device_name> [id]` for giving a name to a device
+ `/rm_device <device_name> [id]` for removing a device
+ `/add_types <type1 type2 ...>` for adding supported datatypes
+ `/rm_types <type1 type2 ...>` for removing supported datatypes
+ `/set_types <type1 type2 ...>` for setting supported datatypes
+ `/link <id|username>` for adding a new device to a user

The result is a `rori/message` json like:
```json
{
     "registered": false,
     "username": "{}"
}
```

And with a `err` value if an error occurs.

## `text/plain`

Contains some text to parse or to show generally

## `alarm`

Contains for example `8:23` (a time). Used generally to trigger an action at the given time.  
Example: https://github.com/AmarOk1412/rori_modules/tree/master/talk/alarm

## `music`

Supports:
+ start
+ stop

Example:
https://github.com/AmarOk1412/rori_modules/tree/master/music
(The client has to handle the *start/stop* order itself, see https://github.com/AmarOk1412/rori_linux_client/blob/master/scripts/alarm.py)

## `command`

Contains a script to execute (example: https://github.com/AmarOk1412/rori_modules/tree/master/command/blackscreen)

# Uses datatypes in clients

By default, a client needs to send `rori/command` and to supports `text/plain` datatypes. Then it can support more datatypes.

Generally, the first thing to do is to log users (using `/register` or nothing if it's already done, for an example, see the [linux client](https://github.com/AmarOk1412/rori_linux_client/issues/new))

Then, the client needs to set its supported datatypes. For example:
```rust
send_interaction_to_rori("/set_types music command alarm", "rori/command");
```
will makes the client supporting `plain/text`, `music`, `command` and the `alarm` datatypes.
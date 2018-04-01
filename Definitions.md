## User
A user for **RORI** is someone who uses the system under an identity. For example, Alice (real person) can uses her phone, her computer linked to **RORI** under the identity *alice@rori* (user for RORI) and an IRC client as an anonymous user.

## Device
A device for **RORI** is a *ring_id*. This device can be linked to a specific user or to the *anonymous* user.

## Multi-devices
A user can uses as many as devices they want. The thing is, **RORI** can choose to interact with only one device of a user. For example, if Alice takes a picture and asks **RORI** to store the photo in a specific folder on her computer, we only have to interact with the endpoint on the computer, not all devices.

## Name-service
Each **RORI** embeds its own name-service. Doc is [here](https://tuleap.ring.cx/plugins/mediawiki/wiki/ring/index.php?title=Name_server_protocol). It's used to perform the translation between a nickname and a *ring_id*.

## Interaction
An interaction is a message sent to **RORI** with its metadatas (`type`, `author`, etc).

## Module
A module is designed to prepare actions to do for the endpoints and to modify **RORI** state.
A module has the following attributes:

+ priority (0 = top priority, then 1, 2...)
+ enabled (boolean)
+ a type (`text`, `music`, etc.)
+ a condition (for `text` module, the condition is a regex to match to activate the module)
+ a path to the script to launch
+ meta datas (like a description, image, dependencies)

# Note: Differences with GNU/Ring

## User
A user for **RING** is a ring_id (in fact, a key pair... but here it's not important)

## Device
A device for **RING** is a daemon using the *ring_id* of a user.

## Multi-devices
If a user has multiple devices, they should be able to get messages and calls on all devices. Not like **RORI**. That's why one *ring_id* is sufficient here.
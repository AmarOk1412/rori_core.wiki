A bridge is a device used by multiple users (+ one anonymous). This can be useful if you want to use RORI on another service, for example IRC, [Discord](https://github.com/AmarOk1412/rori_discord_bot), etc.

**!!WARNING!!: A bridge is directly receiving messages from the service and then send the message to RORI. So, a bridge admin can alterate a message and do whatever he wants. Please, do not link your account with a bridge you can't trust. Moreover if RORI has the ability to do some actions on your devices**.

# Turning a device into a bridge

By default, when communicating with RORI, the device is not considered as a bridge. So, the first thing to do when you are a bridge and want to notify the RORI server, is to send the `/bridgify` (https://github.com/AmarOk1412/rori_core/wiki/Custom-datatypes-handling) and then you will be able to send some `/register`

# How this work for a user

The bridge is keeping the transition from the *service user identifier* (something to identify the user on the bridged service) to the *rori account*. So, for example if *Alice* has an account on RORI and the uid for this user is *alice1412*, when *alice1412* send a message, the bridge will fill the metadatas of the interaction sent with `"sa":"Alice"`. So, when RORI will receives the message, it will check if this bridge is able to send an interaction for the user "Alice" and if so, will handle the interaction.
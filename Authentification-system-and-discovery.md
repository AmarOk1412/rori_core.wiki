# Registration processus

See diagram here
![mermaid-diagram-20180326233850](https://user-images.githubusercontent.com/1888628/37945594-f34d445c-314e-11e8-95b1-6b5e8f79547d.png)

# Discovery

Now, we have an user `alice`, with 2 devices (`pc`, `android`). **RORI**'s name server will provides some endpoints. `/name/alice` will return the *ring id* of the `pc` or `android`. `/name/alice_pc` will return the id of `pc` and `/name/alice_android` the id of `android`.

# Add a new device to an account

This link is made in two steps (the first one is not important).
1. Authentified user say /link device_ring_id
2. device_ring_id say /link user
And that's all.

# Unregister and remove devices

Alice have the ability to revoke a device or to remove her account. `/unregister` will remove all of its devices and remove `/name/alice` too. So someone will be able to re-register `alice`.
`/revoke_device` will revoke the current device and de-link it from her account  (or with a parameter, another device).

# Note
The `add_device` must only be able when recognized as `alice`. Nobody can add a device to another account.
An attacker can directly modify the database **RORI** side. This is not solved here. So *alice* must trust **RORI**.


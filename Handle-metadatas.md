A body and a datatype in a message is generally not enough. For example, if you need to keep informations about an ID, or a channel. The current client using that feature is the [Discord one](https://github.com/AmarOk1412/rori_discord_bot).

So, this is the current structure of an interaction:

```rust
/**
 * Represent a RING interaction, just here to store informations.
 **/
#[derive(Clone)]
pub struct Interaction
{
    pub author_ring_id: String,
    pub body: String,
    pub datatype: String,
    pub metadatas: HashMap<String, String>,
    pub time: Tm
}
```

# Types

Metadatas are handled by the core or the modules. This is the current metadatas definitions:

## "sa" (Source Author)

Represent the author who writes the datas. For example, if your client is a bridge, RORI will see your Ring ID as the author, but also the author from your bridge with that meta-data (and check if this author is authorized)

## "th" (Thread)

To allow a reply to that particular message.

## "rt" (Reply Thread)

To reply directly to that thread.

## "ch" (Channel)

To use when a message is in a channel.

## Example

This is some code from the Discord client:

```rust
payloads.insert(datatype, &*utext.body);
payloads.insert("sa", &*utext.author);
payloads.insert("th", &*utext.id);
payloads.insert("ch", &*utext.channel);
```

# The metadatas processors


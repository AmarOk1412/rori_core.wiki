**NOTE: This feature depends on https://gerrit-ring.savoirfairelinux.com/c/ring-daemon/+/10482 and https://github.com/savoirfairelinux/opendht/pull/347**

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

Now that we have metadatas in Interactions, we should be able to use it in a module.

This is why the Python lib has a `mdprocessor.py` file. This file is here to craft the answer's metadatas from the interaction from the outside. This is for example the basic definition:

```py
from rori import Interaction

class MDProcessor:
    def __init__(self, interaction):
        self.metadatas = interaction.metadatas

    def process(self):
        '''Craft metadatas to answer to a message'''
        return {}


class DirectReplyMDProcessor(MDProcessor):
    def __init__(self, interaction):
        super().__init__(interaction)

    def process(self):
        metadatas = {}
        if 'th' in self.metadatas:
            metadatas.update(rt=self.metadatas['th'])
        if 'ch' in self.metadatas:
            metadatas.update(ch=self.metadatas['ch'])
        return metadatas
```

`DirectReplyMDProcessor` is the most basic `MDProcessor`. It's used to generate a message replying to a thread in a channel.

Now that we have a processor, let's use it in a module:

```py
import random
from rori import DirectReplyMDProcessor, Module

class Module(Module):
    def process(self, interaction):
        '''Dummy module'''
        rmd = DirectReplyMDProcessor(interaction).process()
        self.rori.send_for_best_client("text/plain", interaction.author_ring_id, "dummy", rmd)
        self.stop_processing = True
```
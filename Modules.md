# Activation

## RORI's side

For **RORI** this is what a *Module* is:
```rust
pub struct Module {
    pub condition: Box<Condition>,
    pub name: String,
    pub path: String,
    pub priority: u64,
    pub enabled: bool,
}
```

Basically, this structure contains the name of the module, it's priority (see the module activation loop in #5), if the module is enabled and more interesting:

1. the path to the module.
2. a condition which needs to be fulfilled to activate the module.

## Condition example

Condition is related to the type of a module. For example, **RORI** has **text** modules, like the history one (a module which store all text messages in the database). So, the linked structure for this module will contains a `TextCondition`, an implementation for the `Condition` trait. This `TextCondition` is defined as follow:

```rust
pub struct TextCondition {
    condition: String,
}

impl Condition for TextCondition {
    fn is_fulfilled_by(&self, interaction: &Interaction) -> bool {
        let re = Regex::new(&*self.condition).unwrap();
        re.is_match(&*interaction.body.to_lowercase())
    }
}
```

and the *history* module has for condition: `.*`.
So each new text messages, it will get the interaction and will be activated.

# Architecture

A module is decomposed in several parts:

## Informations in the database

First thing first, a module must be added to the `modules` table in `rori.db`:
```sql
CREATE TABLE modules (
                id          INTEGER PRIMARY KEY,
                name        TEXT,
                priority    INTEGER,
                enabled     BOOLEAN,
                type        TEXT,
                condition   TEXT,
                path        TEXT,
                metadatas   TEXT
                )
```

So:
```
id          name        priority    enabled     type        condition   path        metadatas 
----------  ----------  ----------  ----------  ----------  ----------  ----------  ----------
X           history     0           1           text        .*          history               
```

To add modules into the database there is the `generate_modules.py` and `add_module.py` scripts in the repository

## Python Script

Modules are python3 scripts designed as the following:

```python
class Module:
    def __init__(self, sentences):
        self.rori = RORI.RORI()
        self.stop_processing = False
        self.sentences = sentences

    def process(self, interaction):
        pass

    def continue_processing(self):
        return not self.stop_processing
```

For example, this is what we got for the hello_world module:

```python
import datetime
import random
import re
from rori import DBManager, Module

class Database(DBManager):
    def select_message_from_today(self, author):
        dbcur = self.conn.cursor()
        current_day = str(datetime.datetime.now()).split(' ')[0]
        today_messages = "SELECT body From History Where author_ring_id=\"{0}\" AND tm>= Datetime('{1}');".format(author, current_day)
        return dbcur.execute(today_messages).fetchall()

class Module(Module):
    def process(self, interaction):
        alreadySeen = False
        nbSeen = 0
        for message in Database().select_message_from_today(interaction.author_ring_id):
            m = re.findall(r"^(salut|bonjour|bonsoir|hei|hi|hello|yo|o/)( rori| ?!?)$", message[0], flags=re.IGNORECASE)
            if len(m) > 0:
                nbSeen += 1
                if nbSeen > 1:
                    alreadySeen = True
                    break
        if alreadySeen:
            randomstr = random.choice(["already", "already2", ""])
            string_to_say = self.rori.get_localized_sentence(randomstr, self.sentences)
            res = self.rori.send_for_best_client("text", interaction.author_ring_id, string_to_say)
        else:
            randomstr = random.choice(["salut", "bonjour", "longtime", "o/"])
            string_to_say = self.rori.get_localized_sentence(randomstr, self.sentences)
            res = self.rori.send_for_best_client("text", interaction.author_ring_id, string_to_say)
        self.stop_processing = True
```

So, if someone wants to implement a module, they just have to create a `process` method and if they want to stop the processing at the next priority, set `self.stop_processing` to `True`

## Schedule something

A module is also able to add and remove a task in the scheduler. It can be useful for getting the news at 4pm every day, set up an alarm, etc. So, the python module can import the Scheduler, example:

```python
from rori import Scheduler

# ...
# Schedule every 5 minutes a job to parse feed for the current username
success = Scheduler().add_or_update('parse_feed', interaction.device_author["ring_id"], interaction.get_author(), interaction.metadatas, minutes=5, repeat=True)
```

To add a task:
```python
def add_or_update(self, module, ring_id, username, metadatas, seconds=0, minutes=0, hours=0, days='', at='', repeat=False):
    return task_id
```

To rm a task:

```python
def rm(self, module, author, metadatas):
    return True if success else False
```

For a full example, you can check `rori_modules/command/feed/add/module.py`

## rsc.json

`self.sentences` is a json object which contains some sentences translated in different languages. For now, the choice of the language is a flag in the `RORI` class, but we should handle this in a better way in the future. This is for example the current `rsc.json` of the `hello_world` module:

```json
{
  "salut": {
    "en":"Oh. It's *you.* ",
    "fr_FR":"Oh... c'est toi."
  },
  "bonjour": {
    "en":"Hello",
    "fr_FR":"Bonjour"
  },
  "longtime": {
    "en":"Hello, it's been a long time",
    "fr_FR":"Salut ! Ça faisait un petit bout de temps..."
  },
  "o/": {
    "en":"o/",
    "fr_FR":"o/"
  },
  "already": {
    "en":"Hi, but I already see you",
    "fr_FR":"Re-bonjour"
  },
  "already2": {
    "en":"Are you amnesic?",
    "fr_FR":"Rebonjour !"
  }
}
```

## Loader

Modules are launched by the `launch_module.py` script defined as following:
```python
from rori import Interaction, Module
import os.path

def load_module(path):
    path = path.replace("/", ".")
    if path[len(path)-1] == ".":
        path = path[:-1]
    # TODO pass via importlib module to avoid the exec line
    exec("import %s.module as module" % path, globals())

def exec_module(path, interaction):
    module_path = path
    load_module(module_path)
    if path[-1] == "/":
        path = path[:-1]
    path = "rori_modules/" + path + "/rsc.json"
    sentences = "{}"
    if os.path.isfile(path):
        with open(path, 'r') as f:
            sentences = f.read()
    m = module.Module(sentences)
    m.process(Interaction(interaction))
    return m.continue_processing()
```

So, if the path is `history`, the module should be described in `rori_modules/history/module.py`

# Utils

Some helpers are furnished for writing modules. It is in `rori_modules/rori/*`:

1. `interaction` is here to store interactions like in the Rust part.
2. `module` is the base class of modules. Users should inherit their modules from here.
3. `RORI` contains helper to manipulate **RORI**
4. `utils` contains functions to manipulate the database.
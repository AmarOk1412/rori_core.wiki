TODO

# Goal

# How it works when running

# Related table in the database

This is the table used by the scheduler:

```
CREATE TABLE IF NOT EXISTS scheduler (
    id          INTEGER PRIMARY KEY AUTOINCREMENT,
    module      INTEGER,
    parameter   TEXT,
    at          TEXT,
    seconds     INTEGER,
    minutes     INTEGER,
    hours       INTEGER,
    days        STRING,
    repeat      INTEGER,
    FOREIGN KEY (module) REFERENCES modules(id)
)
```

Note: `parameter` is a serialized JSON used to craft the interaction given to the module to exec. To find the user related to this task, it must at least contains two keys: `username`, `ring_id` or the scheduler will drop the task as invalid.
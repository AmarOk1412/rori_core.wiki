## Life cycle of an interaction

1. Alice send to **RORI** a new interaction.
2. `manager.rs` receives the interaction via `handle_signals`
3. `server.rs` gets the Interaction object and creates a new `ModuleManager`
4. The `ModuleManager` retrieves all modules triggered by the Interaction with the loop in the next section.
5. Modules are executed and can answer or modify **RORI**. 

## module activation loop

```
def process:
    priority = 0 # Start with modules with the top priority
    stop = false
    while not stop:
        # Launch all modules with the same priority
        for each module in modules (with priority == priority && enabled):
            if module.condition.fulfilled:
                result = module.exec()
                if not result: stop = true
         priority += 1
```

## Rules for modules

A module is a python 3 script. which can interact with *rori.db*. A complete issue will be created later. A python 3 library will be created to interact with the database and dbus to interact with **GNU RING**.

See the [module's page](https://github.com/AmarOk1412/rori_core/wiki/Modules) for more details.
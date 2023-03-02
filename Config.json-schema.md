# Config.json schema

`config.json` provides workspace related configurations.<br>

```json5
[
    {
        name: "build_mode",
        label: "Build Mode",
        choices: ["Debug", "Release"],
        default: "Debug"
    }
]
```

Automaton generates a file called `state.json`, these values can be accessed as `${config.build_mode}`.

**NOTE**: It's not possibile to use variables in this file.
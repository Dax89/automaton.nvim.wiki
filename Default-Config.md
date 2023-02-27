```lua
require("automaton").setup({
    debug = false,
    
    icons = {
        launch = "",
        task = ""
    },
    
    events = {
        workspacechanged = function(ws)
          -- "ws" is the current workspace object
        end
    }
})
```
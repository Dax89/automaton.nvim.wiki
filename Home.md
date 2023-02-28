# This wiki is still Work in Progress
```
                                    _                                 _                   
                    /\             | |                               | |                  
                   /  \     _   _  | |_    ___    _ __ ___     __ _  | |_    ___    _ __  
                  / /\ \   | | | | | __|  / _ \  | '_ ` _ \   / _` | | __|  / _ \  | '_ \ 
                 / ____ \  | |_| | | |_  | (_) | | | | | | | | (_| | | |_  | (_) | | | | |
                /_/    \_\  \__,_|  \__|  \___/  |_| |_| |_|  \__,_|  \__|  \___/  |_| |_|
```
Automaton provides VSCode-like Workspace, Tasks and Launch configuration for [NeoVim](https://neovim.io).

# Installation
### Packer
```lua
use {
  "Dax89/automaton.nvim",  
  requires = { 
       {"nvim-lua/plenary.nvim"},
       {"nvim-telescope/telescope.nvim"},
       {"mfussenegger/nvim-dap"} , -- Debug support for 'launch' configurations (Optional)
    }
}
```

### Dependencies
- [Telescope](https://github.com/nvim-telescope/telescope.nvim)
- [Plenary](https://github.com/nvim-lua/plenary.nvim)
- [nvim-dap](https://github.com/mfussenegger/nvim-dap) (Optional)
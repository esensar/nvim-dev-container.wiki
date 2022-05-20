## Sharing neovim configuration with host

By default, even when mounting, local neovim configuration will not be mounted (changed in 0.2.0 - before it was always mounted).

To share host configuration use `attach_mounts` in setup:
```lua
require("devcontainer").setup {
...
  attach_mounts = {
    neovim_config = {
      enabled = true,
      options = { "readonly" }
    },
    neovim_data = {
      enabled = false,
      options = {}
    },
    -- Only useful if using neovim 0.8.0+
    neovim_state = {
      enabled = false,
      options = {}
    },
  },
...
}
```

If you prefer using separate attach commands, or you are using autocommands and attach to the container later, then you need to set `always` flag to `true`, like:
```lua
require("devcontainer").setup {
...
  attach_mounts = {
    always = true,
    neovim_config = {
      enabled = true,
      options = { "readonly" }
    },
    neovim_data = {
      enabled = false,
      options = {}
    },
    -- Only useful if using neovim 0.8.0+
    neovim_state = {
      enabled = false,
      options = {}
    },
  },
...
}
```
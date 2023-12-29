### Devcontainer start and attach

Inspired by #99 - a single command to start and immediately attach to devcontainer. Available in previous version of the plugin, but removed for easier maintenance.

```lua
vim.api.nvim_create_user_command("DevcontainerStartAndAttach", function(_)
  commands.start_auto(nil, true)
end, {
  nargs = 0,
})
```
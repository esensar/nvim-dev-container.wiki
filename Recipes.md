## Statusbar

To add some more information about build status, following snippet can be used. This assumes that lua is used for statusline and appends build status to a string which should be used for statusbar (`status` here):
```lua
local build_status_last = require("devcontainer.status").find_build({ running = true })
if build_status_last then
	status = status
		.. "["
		.. (build_status_last.current_step or "")
		.. "/"
		.. (build_status_last.step_count or "")
		.. "]"
		.. (build_status_last.progress and "(" .. build_status_last.progress .. "%%)" or "")
end
return status
```

It is also useful to add `autocmd` to update statusline:
```lua
vim.api.nvim_create_autocmd("User", {
	pattern = "DevcontainerBuildProgress",
	callback = function()
		vim.cmd("redrawstatus")
	end,
})
```
Or in vimscript:
```vim
autocmd User DevcontainerBuildProgress redrawstatus
```

## Full screen terminal when attaching

Please note that this is pretty buggy and will not be needed when [#30](https://codeberg.org/esensar/nvim-dev-container/issues/30) gets merged.

```lua
require("devcontainer").setup {
...
    terminal_handler = function(command)
	local laststatus = vim.o.laststatus
	vim.cmd("tabnew")
	local bufnr = vim.api.nvim_get_current_buf()
	vim.o.laststatus = 0
	local au_id = vim.api.nvim_create_augroup("devcontainer.docker.terminal", {})
	vim.api.nvim_create_autocmd("BufEnter", {
		buffer = bufnr,
		group = au_id,
		callback = function()
			vim.o.laststatus = 0
                        vim.cmd("set lines+=1")
		end,
	})
	vim.api.nvim_create_autocmd("BufLeave", {
		buffer = bufnr,
		group = au_id,
		callback = function()
			vim.o.laststatus = laststatus
                        vim.cmd("set lines-=1")
		end,
	})
	vim.api.nvim_create_autocmd("BufDelete", {
		buffer = bufnr,
		group = au_id,
		callback = function()
			vim.o.laststatus = laststatus
                        vim.cmd("set lines-=1")
			vim.api.nvim_del_augroup_by_id(au_id)
		end,
	})
	vim.fn.termopen(command)

    end
...
}
```

## Custom commands

Check out [Useful custom commands](useful-custom-commands) page.
_ℹ️ These integrations are not optimized for performance. Performance can be improved by adding cache for these._

## [lazy.nvim](https://github.com/folke/lazy.nvim)

```lua
local lazy = Item({
  hidden = function()
    return not require("lazy.status").has_updates()
  end,
  content = function()
    return require("lazy.status").updates()
  end,
  on_click = function()
    require("lazy").update()
  end,
})
```
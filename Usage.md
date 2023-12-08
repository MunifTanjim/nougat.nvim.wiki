### Set Statusline

```lua
local nougat = require("nougat")
local Bar = require("nougat.bar")

local stl = Bar("statusline")

nougat.set_statusline(stl)
```

### Set separate Statusline for Unfocused Windows

```lua
local stl = Bar("statusline")
local stl_inactive = Bar("statusline")

nougat.set_statusline(function(ctx)
  return ctx.is_focused and stl or stl_inactive
end)
```

### Set filetype specific Statusline

```lua
local stl_fugitive = Bar("statusline")
local stl_help = Bar("statusline")

for ft, stl_ft in pairs({
  fugitive = stl_fugitive,
  help = stl_help,
}) do
  nougat.set_statusline(stl_ft, { filetype = ft })
end
```

### Add Items to Statusline

```lua
local nut = {
  buf = {
    filename = require("nougat.nut.buf.filename").create,
    filetype = require("nougat.nut.buf.filetype").create,
  },
  git = {
    branch = require("nougat.nut.git.branch").create,
  },
  mode = require("nougat.nut.mode").create,
  spacer = require("nougat.nut.spacer").create,
}

stl:add_item(nut.mode({
  prefix = " ",
  suffix = " ",
}))
stl:add_item(nut.git.branch({
  hl = { bg = "gray", fg = "black" },
  prefix = "  ",
  suffix = " ",
}))
stl:add_item(nut.buf.filename({
  prefix = " ",
  suffix = " ",
}))
stl:add_item(nut.spacer())
stl:add_item(nut.buf.filetype({
  prefix = " ",
  suffix = " ",
}))
stl:add_item("[nougat.nvim]")
```

### Use Responsive Breakpoints

```lua
local breakpoint = { l = 1, m = 2, s = 3 }
local breakpoints = { [breakpoint.l] = math.huge, [breakpoint.m] = 128, [breakpoint.s] = 80 }

stl:add_item(nut.buf.filename({
  prefix = " ",
  suffix = " ",
  config = {
    modifier = ":.",
    [breakpoint.m] = {
      format = function(name)
        return table.concat({ vim.fn.pathshorten(vim.fn.fnamemodify(name, ":h")), "/", vim.fn.fnamemodify(name, ":t") })
      end,
    },
    [breakpoint.s] = { modifier = ":t", format = false },
  },
}))
```
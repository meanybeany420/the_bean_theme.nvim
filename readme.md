# <span style="color:#bb8861">bean_theme.nvim </span>

### The Bean theme:

The bean theme has pastel like muddy and earthy undertones which create this dim and dusty feel.

## Features
- Dark background
- Muted syntax colours
- Treesitter support
- LSP semantic token support
- Diagnostic highlights
- Plugin highlights for snacks and indent guides

---

# Preview
![preview](assets/screenshot_2026-05-10_12-28-34.png)
![preview](assets/screenshot_2026-05-10_12-29-04.png)
![preview](assets/screenshot_2026-05-10_12-30-07.png)

---

## install

With lazy.nvim already set up to import `lua/plugins`, save this as `~/.config/nvim/lua/plugins/bean-theme.lua`:

```lua
return {
  {
    "meanybeany420/the_bean_theme.nvim",
    lazy = false,
    priority = 1000,
    config = function()
      vim.cmd.colorscheme("bean_theme")
    end,
  },
}
```
Run `:Lazy sync`, then restart Neovim. Use `vim.cmd.colorscheme("bean_refined")` instead for the higher-contrast variant.

### local development

To work on the theme locally, clone it first:

```sh
git clone https://github.com/meanybeany420/the_bean_theme.nvim.git ~/bean.nvim
```

Use this instead of the config above. Change `dir` if you cloned it somewhere else.

```lua
return {
  {
    dir = vim.fn.expand("~/bean.nvim"),
    name = "bean_theme",
    lazy = false,
    priority = 1000,
    config = function()
      vim.cmd.colorscheme("bean_theme")
    end,
  },
}
```

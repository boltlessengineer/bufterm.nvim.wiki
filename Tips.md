# Useful native terminal settings

You can use following codes to enhance your neovim's integrated terminal workflow.

## Set terminal window's minimal UI

```lua
-- Use BufWinEnter than TermOpen
-- You can't set window-local options before buffer is shown
vim.api.nvim_create_autocmd('BufWinEnter', {
  pattern = 'term://*',
  callback = function()
    vim.cmd [[
      setlocal nonu
      setlocal nonu
      setlocal nornu
      setlocal signcolumn=no
      setlocal nocursorline
      setlocal scrolloff=0
    ]]
  end
})
```

## Stay insert-mode when entering terminal buffer

```lua
vim.api.nvim_create_autocmd({'TermOpen', 'BufWinEnter', 'WinEnter'}, {
  pattern = 'term://*',
  callback = function()
    vim.cmd.startinsert()
  end,
})
vim.api.nvim_create_autocmd('BufLeave', {
  pattern = 'term://*',
  callback = function()
    vim.cmd.stopinsert()
  end,
})

-- navigate window using <C-w> in terminal-mode
vim.keymap.set('t', '<C-w>', [[<C-\><C-o><C-w>]])
```

## Close terminal buffer on exit

```lua
vim.api.nvim_create_autocmd('TermClose', {
  callback = function (opts)
    if vim.api.nvim_buf_is_loaded(opts.buf) then
      vim.api.nvim_buf_delete(opts.buf, { force = true })
    end
  end,
})
```
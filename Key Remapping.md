# Nvim Keybinding Guide

This guide explains the keybindings set up in the provided Nvim configuration.

## Lazy Plugin
- **`<leader>l`**: Opens the Lazy plugin manager.
  - **Command**: `:Lazy`

## Moving Lines
- **`<M-u>`**: Moves the current line down.
  - **Command**: `:m .+1<CR>==`
  
- **`<M-i>`**: Moves the current line up.
  - **Command**: `:m .-2<CR>==`

- **`<C-M-u>`** (Visual mode): Moves the selected lines down.
  - **Command**: `:m '>+1<CR>gv=gv`
  
- **`<C-M-i>`** (Visual mode): Moves the selected lines up.
  - **Command**: `:m '<-2<CR>gv=gv`

## Select All
- **`<C-a>`**: Selects the entire file in normal mode.
  - **Command**: `ggVG$`
  
- **`<C-a>`** (Insert mode): Selects the entire file by exiting insert mode and selecting the whole file.
  - **Command**: `<ESC>ggVG$`

## Window Management
- **`<C-c>`**: Closes the current window.
  - **Command**: `:q<CR>`

- **`<leader>q`**: Forces the closing of the current window without saving.
  - **Command**: `:q!<CR>`

- **`<leader>wq`**: Saves and closes the current window.
  - **Command**: `:wq<CR>`

## Clipboard Management
- **`Y`** (Normal and Visual modes): Copies the selected text to the system clipboard.
  - **Command**: `"+y`

## Terminal Management
- **`<C-t>`**: Opens a terminal in a new window.
  - **Command**: `:term<CR>`

- **`<Esc>`** (Terminal mode): Exits terminal mode and returns to normal mode.
  - **Command**: `<C-\><C-n>`

## Disable Arrow Keys and Mouse
- All arrow keys and mouse scroll actions are disabled in normal, visual, and insert modes.

## Opening a New File
- **`<leader>n`**: Opens a new, empty file.
  - **Command**: `:enew<CR>`

## Split Navigation and Creation
These keybindings allow you to navigate between splits or create new splits if no split exists in the specified direction.

- **`<C-h>`**: Moves to the left split or creates one if none exists.
  
- **`<C-j>`**: Moves to the bottom split or creates one if none exists.
  
- **`<C-k>`**: Moves to the top split or creates one if none exists.
  
- **`<C-l>`**: Moves to the right split or creates one if none exists.

- **`<C-c>`**: Closes the current split.
  - **Command**: `<C-w>c`


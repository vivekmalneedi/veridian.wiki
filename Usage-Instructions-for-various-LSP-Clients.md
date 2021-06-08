
The configurations below are examples based on my own preferences, feel free to disregard parts you don't need

### [vscode](https://github.com/vivekmalneedi/veridian/tree/master/extensions/vscode)
- download veridian.vsix from the latest release
- install the extension using one of the two following methods
  - In the extensions tab, click on the 3 dots, then click `Install from VSIX` and choose `veridian.vsix`
  - Run `code --install-extension veridian.vsix`

### [coc.nvim](https://github.com/neoclide/coc.nvim)

In `coc-settings.json`:

```json
{
  "languageserver": {
    "veridian": {
      "command": "veridian",
      "filetypes": ["systemverilog", "verilog"]
    }
}
```

### [Neovim Built-In LSP Client](https://neovim.io/doc/user/lsp.html)

In your vim config, usually `init.vim`:
```vim
lua <<EOF
local util = require 'lspconfig/util'
local nvim_lsp = require'lspconfig'
local root_pattern = util.root_pattern("veridian.yml", ".git")
local configs = require'nvim_lsp/configs'
    configs.veridian = {
      default_config = {
        cmd = {"veridian"};
        filetypes = {"systemverilog", "verilog"};
        root_dir = function(fname)
            local filename = util.path.is_absolute(fname) and fname
                or util.path.join(vim.loop.cwd(), fname)
            return root_pattern(filename) or util.path.dirname(filename)
        end;
        settings = {};
      };
    }
nvim_lsp.veridian.setup{} 
EOF
```
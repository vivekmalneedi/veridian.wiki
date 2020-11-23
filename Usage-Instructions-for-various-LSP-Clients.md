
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
I recommend installing the [completion-nvim](https://github.com/nvim-lua/completion-nvim) plugin for a slightly nicer completion experience.

In your vim config, usually `init.vim`:
```vim
lua <<EOF
local util = require 'nvim_lsp/util'
local nvim_lsp = require'nvim_lsp'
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
-- if using the completion-nvim plugin
nvim_lsp.veridian.setup{on_attach=require'completion'.on_attach} 
EOF

" format on save
autocmd BufWritePre *.sv lua vim.lsp.buf.formatting_sync(nil, 1000)
autocmd BufWritePre *.v lua vim.lsp.buf.formatting_sync(nil, 1000)

nnoremap <silent> <c-]> <cmd>lua vim.lsp.buf.definition()<CR>
nnoremap <silent> K     <cmd>lua vim.lsp.buf.hover()<CR>
nnoremap <silent> gD    <cmd>lua vim.lsp.buf.implementation()<CR>
nnoremap <silent> <c-k> <cmd>lua vim.lsp.buf.signature_help()<CR>
nnoremap <silent> 1gD   <cmd>lua vim.lsp.buf.type_definition()<CR>
nnoremap <silent> gr    <cmd>lua vim.lsp.buf.references()<CR>
nnoremap <silent> g0    <cmd>lua vim.lsp.buf.document_symbol()<CR>
nnoremap <silent> gW    <cmd>lua vim.lsp.buf.workspace_symbol()<CR>
nnoremap <silent> gd    <cmd>lua vim.lsp.buf.declaration()<CR>

" The following settings are recommended by completion-nvim
" Use <Tab> and <S-Tab> to navigate through popup menu
inoremap <expr> <Tab>   pumvisible() ? "\<C-n>" : "\<Tab>"
inoremap <expr> <S-Tab> pumvisible() ? "\<C-p>" : "\<S-Tab>"

" Set completeopt to have a better completion experience
set completeopt=menuone,noinsert,noselect

" Avoid showing message extra message when using completion
set shortmess+=c
```
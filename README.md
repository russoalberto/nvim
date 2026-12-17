### Personal nvim config

## Dependencies (Arch Linux)

```bash
sudo pacman -S --needed neovim git fzf ripgrep curl unzip tar gzip \
  gcc make tree-sitter-cli nodejs npm go dotnet-sdk opentofu
```

- `neovim` (>= 0.13), `git`: editor e bootstrap di lazy.nvim
- `fzf`, `ripgrep`: fzf-lua (grep e tags)
- `curl`, `unzip`, `tar`, `gzip`: download di Mason / nvim-treesitter
- `gcc`, `make`, `tree-sitter-cli` (>= 0.26.1): build dei parser Treesitter
- `nodejs`, `npm`: LSP/formatter installati via npm da Mason
- `go`: Mason compila `sqls` dai sorgenti
- `dotnet-sdk`: easy-dotnet e Roslyn LSP
- `opentofu`: `tofu fmt` per Terraform/OpenTofu

Opzionali: `fd` (find migliore in fzf-lua), `wget` al posto di `curl`,
`herdr` (app >= 0.1.11, non in repo Arch) con le CLI `claude`/`opencode`.

Tool .NET esterni (fuori da pacman):

```bash
dotnet tool install -g EasyDotnet
# roslyn-language-server viene installato automaticamente da easy-dotnet se manca
export PATH="$PATH:$HOME/.dotnet/tools"
```

Gli altri LSP e formatter (`angularls`, `ts_ls`, `prismals`, `tofu-ls`,
`prettier`, `stylua`, `csharpier`, ecc.) sono gestiti da Mason e non richiedono
pacchetti pacman aggiuntivi.

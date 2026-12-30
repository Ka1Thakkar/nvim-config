# Neovim configuration

My Neovim setup, built on [LazyVim](https://www.lazyvim.org).

## What's in it

- **Theme:** Rosé Pine with a transparent background. Catppuccin, Candyland and Ethereal are installed as alternatives.
- **Languages:** Go, Java, Kotlin, Python, TypeScript, Vue, Tailwind, Prisma, SQL, Docker, JSON, YAML and Markdown, through LazyVim extras.
- **Formatting and linting:** Prettier, Black and ESLint.
- **Editing:** Harpoon, Leap, Copilot, and the mini.nvim surround, comment, move and files modules.
- **Dashboard:** a custom start screen with alpha-nvim.
- **Git:** gitsigns, with `<leader>gh` to preview a hunk and `<leader>gt` to toggle line blame.

The full list of extras is in [`lazyvim.json`](lazyvim.json), and plugins are set up in [`lua/config/lazy.lua`](lua/config/lazy.lua).

## Install

Back up any existing config first, then clone into Neovim's config folder.

Linux and macOS:

```bash
git clone https://github.com/Ka1Thakkar/nvim-config.git ~/.config/nvim
```

Windows (PowerShell):

```powershell
git clone https://github.com/Ka1Thakkar/nvim-config.git $env:LOCALAPPDATA\nvim
```

Open Neovim. lazy.nvim installs itself and the plugins on first start.

## License

Apache-2.0. See [LICENSE](LICENSE).

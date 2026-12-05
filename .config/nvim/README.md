# Neovim

Минималистичная IDE-конфигурация на базе `init.vim` + `vim-plug` с прозрачным фоном под Wayland/Kitty и полной поддержкой русской раскладки.

| NERDTree + прозрачность | Код + LSP + Airline | Встроенная шпаргалка (`:dock`) |
|---|---|---|
| ![NERDTree](../../assets/nvim-nerdtree.jpg) | ![Code](../../assets/nvim-code.jpg) | ![Cheatsheet](../../assets/nvim-cheatsheet.jpg) |

| Встроенный Yazi | Плавающий терминал (`fastfetch`) |
|---|---|
| ![Yazi](../../assets/nvim-yazi.jpg) | ![Terminal](../../assets/nvim-terminal.jpg) |

## Основные фишки

- **Полная работа на русской раскладке:**
  - настроен `langmap` для Normal mode и аббревиатуры `:ц`, `:й`, `:цй`;
  - выход из Insert mode по `jj` и `оо`;
  - продублированы все основные бинды (`<Space>в` для NERDTree, `<Space>р/д/о/л` для окон, `псс`/`пс` для комментариев).
- **IDE-навигация и мышь:**
  - `Ctrl + Click` и `Ctrl + Enter` — переход к определению (`vim.lsp.buf.definition()`);
  - боковые кнопки мыши (`X1Mouse` / `X2Mouse`) — назад и вперёд по истории (`Ctrl+O` / `Ctrl+I`);
  - `NERDTree` со статусами Git и навигацией в стиле Yazi (`h` — вверх/закрыть, `l` — открыть);
  - перемещение строк вверх/вниз через `Alt+J` / `Alt+K` (и стрелки) в Normal и Visual режимах;
  - отступы в Visual mode через `Tab` / `Shift+Tab`.
- **Встроенная документация:**
  - `cheatsheet.md` (`:dock`) и `vimdoc.md` (`:vimdock`) — открываются прямо в редакторе.
- **Стек плагинов:**
  - `onedark.nvim`, `vim-airline`, `nerdtree` + `vim-devicons` + `nerdtree-git-plugin`;
  - `nvim-treesitter`, `telescope.nvim` + `plenary.nvim`;
  - `mason.nvim`, `mason-lspconfig.nvim`, `nvim-lspconfig`.

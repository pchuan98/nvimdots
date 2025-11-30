# NvimDots 插件清单与分类

本文档详细列出了 nvimdots 配置中使用的所有插件，按功能分类，包括每个插件的作用和项目地址。

---

## 📦 插件管理器

### lazy.nvim
- **作用**: Neovim 插件管理器，提供延迟加载、性能优化等功能
- **为什么使用**: 现代化的插件管理方案，启动速度快，支持延迟加载
- **项目地址**: https://github.com/folke/lazy.nvim

---

## 🎯 代码补全类 (Completion)

### 1. LSP 相关

#### nvim-lspconfig
- **作用**: Neovim 官方 LSP 客户端配置集合
- **为什么使用**: 提供各种语言服务器的快速配置，是 LSP 功能的核心
- **项目地址**: https://github.com/neovim/nvim-lspconfig

#### lspsaga.nvim
- **作用**: 增强型 LSP UI，提供更美观的代码操作、诊断等界面
- **为什么使用**: 改善 LSP 的用户体验，提供浮动窗口、面包屑导航等功能
- **项目地址**: https://github.com/nvimdev/lspsaga.nvim

#### glance.nvim
- **作用**: LSP 引用、定义查看器，提供预览窗口
- **为什么使用**: 快速预览函数定义、引用，不需要跳转
- **项目地址**: https://github.com/DNLHC/glance.nvim

#### lsp_signature.nvim
- **作用**: 函数签名提示
- **为什么使用**: 在编写函数调用时显示参数信息
- **项目地址**: https://github.com/ray-x/lsp_signature.nvim

#### tiny-inline-diagnostic.nvim
- **作用**: 内联显示诊断信息
- **为什么使用**: 在代码行末显示错误/警告信息，不遮挡代码
- **项目地址**: https://github.com/rachartier/tiny-inline-diagnostic.nvim

#### lsp-format-modifications.nvim
- **作用**: 只格式化修改过的代码
- **为什么使用**: 在大型项目中避免格式化整个文件，只格式化变更部分
- **项目地址**: https://github.com/joechrisellis/lsp-format-modifications.nvim

### 2. Mason (LSP/DAP/Linter 安装器)

#### mason.nvim
- **作用**: LSP/DAP/Linter 等工具的安装管理器
- **为什么使用**: 统一管理各种开发工具的安装和更新
- **项目地址**: https://github.com/williamboman/mason.nvim

#### mason-lspconfig.nvim
- **作用**: Mason 与 lspconfig 的桥接插件
- **为什么使用**: 自动配置通过 Mason 安装的语言服务器
- **项目地址**: https://github.com/williamboman/mason-lspconfig.nvim

#### mason-null-ls.nvim
- **作用**: Mason 与 null-ls 的桥接插件
- **为什么使用**: 自动配置通过 Mason 安装的格式化工具和 linter
- **项目地址**: https://github.com/jay-babu/mason-null-ls.nvim

#### mason-nvim-dap.nvim
- **作用**: Mason 与 nvim-dap 的桥接插件
- **为什么使用**: 自动配置通过 Mason 安装的调试适配器
- **项目地址**: https://github.com/jay-babu/mason-nvim-dap.nvim

### 3. 格式化与 Linting

#### none-ls.nvim (原 null-ls.nvim)
- **作用**: 将命令行工具转换为 LSP 诊断、格式化等功能
- **为什么使用**: 支持各种格式化工具和 linter，补充 LSP 功能
- **项目地址**: https://github.com/nvimtools/none-ls.nvim

#### neoconf.nvim
- **作用**: 项目级和全局 LSP 配置管理
- **为什么使用**: 为不同项目提供不同的 LSP 配置
- **项目地址**: https://github.com/folke/neoconf.nvim

### 4. 自动补全

#### nvim-cmp
- **作用**: 自动补全引擎
- **为什么使用**: 功能强大、可扩展的补全框架
- **项目地址**: https://github.com/hrsh7th/nvim-cmp

#### cmp-nvim-lsp
- **作用**: nvim-cmp 的 LSP 补全源
- **为什么使用**: 从 LSP 获取补全建议
- **项目地址**: https://github.com/hrsh7th/cmp-nvim-lsp

#### cmp-buffer
- **作用**: nvim-cmp 的缓冲区补全源
- **为什么使用**: 从当前缓冲区内容获取补全
- **项目地址**: https://github.com/hrsh7th/cmp-buffer

#### cmp-path
- **作用**: nvim-cmp 的路径补全源
- **为什么使用**: 自动补全文件路径
- **项目地址**: https://github.com/hrsh7th/cmp-path

#### cmp-spell
- **作用**: nvim-cmp 的拼写检查补全源
- **为什么使用**: 提供拼写建议
- **项目地址**: https://github.com/f3fora/cmp-spell

#### cmp-tmux
- **作用**: nvim-cmp 的 tmux 补全源
- **为什么使用**: 从其他 tmux 窗格获取补全
- **项目地址**: https://github.com/andersevenrud/cmp-tmux

#### cmp-latex-symbols
- **作用**: nvim-cmp 的 LaTeX 符号补全源
- **为什么使用**: 编写 LaTeX 时补全数学符号
- **项目地址**: https://github.com/kdheepak/cmp-latex-symbols

#### cmp-under-comparator
- **作用**: nvim-cmp 的排序比较器
- **为什么使用**: 改善补全项的排序，将下划线开头的项排在后面
- **项目地址**: https://github.com/lukas-reineke/cmp-under-comparator

### 5. 代码片段

#### LuaSnip
- **作用**: Lua 编写的代码片段引擎
- **为什么使用**: 高性能、可扩展的代码片段系统
- **项目地址**: https://github.com/L3MON4D3/LuaSnip

#### cmp_luasnip
- **作用**: nvim-cmp 的 LuaSnip 补全源
- **为什么使用**: 在补全菜单中显示代码片段
- **项目地址**: https://github.com/saadparwaiz1/cmp_luasnip

#### friendly-snippets
- **作用**: 各种语言的代码片段集合
- **为什么使用**: 提供开箱即用的常用代码片段
- **项目地址**: https://github.com/rafamadriz/friendly-snippets

### 6. AI 辅助编程

#### copilot.lua
- **作用**: GitHub Copilot 的 Lua 实现
- **为什么使用**: AI 代码补全，提高编码效率
- **项目地址**: https://github.com/zbirenbaum/copilot.lua

#### copilot-cmp
- **作用**: 将 Copilot 集成到 nvim-cmp
- **为什么使用**: 在补全菜单中显示 Copilot 建议
- **项目地址**: https://github.com/zbirenbaum/copilot-cmp

---

## ✏️ 编辑器功能类 (Editor)

### 1. 会话管理

#### persisted.nvim
- **作用**: 自动会话管理
- **为什么使用**: 保存和恢复编辑会话，快速回到工作状态
- **项目地址**: https://github.com/olimorris/persisted.nvim

### 2. 括号与引号自动配对

#### autoclose.nvim
- **作用**: 自动闭合括号、引号等
- **为什么使用**: 自动补全成对的符号，提高编码效率
- **项目地址**: https://github.com/m4xshen/autoclose.nvim

### 3. 大文件优化

#### faster.nvim
- **作用**: 大文件加载优化
- **为什么使用**: 打开大文件时自动禁用某些功能，提高性能
- **项目地址**: https://github.com/pteroctopus/faster.nvim

### 4. 缓冲区管理

#### nvim-bufdel
- **作用**: 智能缓冲区删除
- **为什么使用**: 删除缓冲区时保持窗口布局
- **项目地址**: https://github.com/ojroques/nvim-bufdel

### 5. 快速跳转

#### flash.nvim
- **作用**: 快速跳转到屏幕任意位置
- **为什么使用**: 现代化的跳转方式，支持多种跳转模式
- **项目地址**: https://github.com/folke/flash.nvim

#### hop.nvim
- **作用**: EasyMotion 风格的快速跳转
- **为什么使用**: 基于字符的快速导航
- **项目地址**: https://github.com/smoka7/hop.nvim

### 6. 注释

#### Comment.nvim
- **作用**: 智能注释插件
- **为什么使用**: 快速注释/取消注释代码，支持多种语言
- **项目地址**: https://github.com/numToStr/Comment.nvim

### 7. Git 相关

#### diffview.nvim
- **作用**: Git diff 查看器
- **为什么使用**: 美观的 diff 界面，支持文件历史浏览
- **项目地址**: https://github.com/sindrets/diffview.nvim

### 8. 文本对齐

#### mini.align
- **作用**: 文本对齐工具
- **为什么使用**: 快速对齐代码中的赋值语句、注释等
- **项目地址**: https://github.com/echasnovski/mini.align

### 9. 光标下单词高亮

#### mini.cursorword
- **作用**: 高亮显示光标下的单词
- **为什么使用**: 快速识别相同的变量或单词
- **项目地址**: https://github.com/echasnovski/mini.cursorword

### 10. 颜色高亮

#### nvim-highlight-colors
- **作用**: 高亮显示颜色代码
- **为什么使用**: 在代码中直接显示颜色值的颜色
- **项目地址**: https://github.com/brenoprata10/nvim-highlight-colors

### 11. 搜索优化

#### vim-cool
- **作用**: 自动禁用搜索高亮
- **为什么使用**: 移动光标后自动清除搜索高亮，避免干扰
- **项目地址**: https://github.com/romainl/vim-cool

### 12. 权限提升

#### suda.vim
- **作用**: 使用 sudo 权限读写文件
- **为什么使用**: 在 Neovim 内部处理需要 root 权限的文件
- **项目地址**: https://github.com/lambdalisue/suda.vim

### 13. 缩进检测

#### vim-sleuth
- **作用**: 自动检测文件缩进设置
- **为什么使用**: 自适应不同项目的缩进风格
- **项目地址**: https://github.com/tpope/vim-sleuth

### 14. 搜索替换

#### grug-far.nvim
- **作用**: 多文件搜索和替换
- **为什么使用**: 强大的项目级搜索替换工具
- **项目地址**: https://github.com/MagicDuck/grug-far.nvim

### 15. Treesitter 相关

#### nvim-treesitter
- **作用**: Treesitter 集成，提供语法高亮、缩进等功能
- **为什么使用**: 更准确的语法分析和高亮
- **项目地址**: https://github.com/nvim-treesitter/nvim-treesitter

#### nvim-treesitter-textobjects
- **作用**: 基于 Treesitter 的文本对象
- **为什么使用**: 提供函数、类等语义级别的文本对象
- **项目地址**: https://github.com/nvim-treesitter/nvim-treesitter-textobjects

#### nvim-treehopper
- **作用**: 基于 Treesitter 的快速跳转
- **为什么使用**: 在语法树节点间快速跳转
- **项目地址**: https://github.com/mfussenegger/nvim-treehopper

#### vim-matchup
- **作用**: 增强的 % 匹配跳转
- **为什么使用**: 在配对符号、关键字间跳转
- **项目地址**: https://github.com/andymass/vim-matchup

#### nvim-ts-autotag
- **作用**: 自动闭合和重命名 HTML/XML 标签
- **为什么使用**: 编写 HTML/JSX 时自动处理标签
- **项目地址**: https://github.com/windwp/nvim-ts-autotag

#### rainbow-delimiters.nvim
- **作用**: 彩虹括号
- **为什么使用**: 用不同颜色显示嵌套的括号，提高可读性
- **项目地址**: https://github.com/HiPhish/rainbow-delimiters.nvim

#### nvim-treesitter-context
- **作用**: 显示当前代码的上下文
- **为什么使用**: 在滚动时保持函数/类定义可见
- **项目地址**: https://github.com/nvim-treesitter/nvim-treesitter-context

#### nvim-ts-context-commentstring
- **作用**: 基于上下文的注释字符串
- **为什么使用**: 在嵌入式语言中使用正确的注释符号
- **项目地址**: https://github.com/JoosepAlviste/nvim-ts-context-commentstring

---

## 🌍 语言特定支持 (Lang)

### 1. QuickFix 增强

#### nvim-bqf
- **作用**: 增强的 QuickFix 窗口
- **为什么使用**: 更好的 QuickFix 界面和预览功能
- **项目地址**: https://github.com/kevinhwang91/nvim-bqf

### 2. Go 语言

#### go.nvim
- **作用**: Go 语言开发工具集
- **为什么使用**: 提供 Go 特有的功能，如 struct tags、测试等
- **项目地址**: https://github.com/ray-x/go.nvim

#### guihua.lua
- **作用**: go.nvim 的依赖，提供 UI 组件
- **为什么使用**: 为 go.nvim 提供浮动窗口等 UI
- **项目地址**: https://github.com/ray-x/guihua.lua

### 3. Rust 语言

#### rustaceanvim
- **作用**: Rust 开发工具集
- **为什么使用**: 提供 Rust 特有功能，如 cargo 集成、宏展开等
- **项目地址**: https://github.com/mrcjkb/rustaceanvim

#### crates.nvim
- **作用**: Cargo.toml 依赖管理
- **为什么使用**: 显示 crate 版本信息，管理依赖
- **项目地址**: https://github.com/Saecki/crates.nvim

### 4. Markdown

#### render-markdown.nvim
- **作用**: Markdown 实时渲染
- **为什么使用**: 在编辑器中预览 Markdown 渲染效果
- **项目地址**: https://github.com/MeanderingProgrammer/render-markdown.nvim

#### markdown-preview.nvim
- **作用**: Markdown 浏览器预览
- **为什么使用**: 在浏览器中预览 Markdown
- **项目地址**: https://github.com/iamcco/markdown-preview.nvim

### 5. CSV

#### csv.vim
- **作用**: CSV 文件编辑
- **为什么使用**: 提供 CSV 文件的列对齐、导航等功能
- **项目地址**: https://github.com/chrisbra/csv.vim

---

## 🎨 用户界面类 (UI)

### 1. 启动页

#### alpha-nvim
- **作用**: 可定制的启动页
- **为什么使用**: 提供美观的启动界面和快捷操作
- **项目地址**: https://github.com/goolord/alpha-nvim

### 2. 标签页

#### bufferline.nvim
- **作用**: 美化的缓冲区标签栏
- **为什么使用**: 提供类似浏览器标签页的缓冲区管理界面
- **项目地址**: https://github.com/akinsho/bufferline.nvim

### 3. 主题

#### catppuccin
- **作用**: Catppuccin 配色主题
- **为什么使用**: 美观的配色方案，护眼且现代
- **项目地址**: https://github.com/catppuccin/nvim

### 4. Git 状态

#### gitsigns.nvim
- **作用**: Git 变更标记
- **为什么使用**: 在行号旁显示 Git 增删改状态
- **项目地址**: https://github.com/lewis6991/gitsigns.nvim

### 5. 缩进线

#### indent-blankline.nvim
- **作用**: 显示缩进参考线
- **为什么使用**: 提高代码可读性，显示缩进层级
- **项目地址**: https://github.com/lukas-reineke/indent-blankline.nvim

### 6. 状态栏

#### lualine.nvim
- **作用**: 美化的状态栏
- **为什么使用**: 显示文件信息、Git 状态、LSP 等信息
- **项目地址**: https://github.com/nvim-lualine/lualine.nvim

### 7. 平滑滚动

#### neoscroll.nvim
- **作用**: 平滑滚动动画
- **为什么使用**: 提供更流畅的滚动体验
- **项目地址**: https://github.com/karb94/neoscroll.nvim

### 8. 通知

#### nvim-notify
- **作用**: 美化的通知系统
- **为什么使用**: 提供更好看的消息提示
- **项目地址**: https://github.com/rcarriga/nvim-notify

### 9. 高亮注解

#### paint.nvim
- **作用**: 自定义高亮规则
- **为什么使用**: 为特定文本模式添加高亮
- **项目地址**: https://github.com/folke/paint.nvim

### 10. 窗口分割

#### smart-splits.nvim
- **作用**: 智能窗口分割和调整
- **为什么使用**: 更好的窗口管理和大小调整
- **项目地址**: https://github.com/mrjones2014/smart-splits.nvim

### 11. 边栏管理

#### edgy.nvim
- **作用**: 边栏窗口管理
- **为什么使用**: 统一管理侧边栏窗口布局
- **项目地址**: https://github.com/folke/edgy.nvim

### 12. TODO 注释

#### todo-comments.nvim
- **作用**: 高亮 TODO 注释
- **为什么使用**: 快速识别和导航 TODO、FIXME 等注释
- **项目地址**: https://github.com/folke/todo-comments.nvim

### 13. 滚动条

#### nvim-scrollview
- **作用**: 显示滚动条和标记
- **为什么使用**: 提供可视化的滚动位置参考
- **项目地址**: https://github.com/dstein64/nvim-scrollview

### 14. 图标

#### nvim-web-devicons
- **作用**: 文件类型图标
- **为什么使用**: 为文件和文件类型提供图标
- **项目地址**: https://github.com/nvim-tree/nvim-web-devicons

---

## 🔧 工具类 (Tool)

### 1. Git 工具

#### vim-fugitive
- **作用**: Git 命令集成
- **为什么使用**: 在 Neovim 中执行 Git 操作
- **项目地址**: https://github.com/tpope/vim-fugitive

#### vim-rhubarb
- **作用**: GitHub 集成
- **为什么使用**: 为 fugitive 添加 GitHub 支持
- **项目地址**: https://github.com/tpope/vim-rhubarb

#### advanced-git-search.nvim
- **作用**: 高级 Git 搜索
- **为什么使用**: 在 Git 历史中搜索
- **项目地址**: https://github.com/aaronhallaert/advanced-git-search.nvim

### 2. 文件浏览

#### nvim-tree.lua
- **作用**: 文件浏览器
- **为什么使用**: 树形目录浏览和文件管理
- **项目地址**: https://github.com/nvim-tree/nvim-tree.lua

#### dropbar.nvim
- **作用**: 面包屑导航栏
- **为什么使用**: 显示文件路径和代码符号的层级导航
- **项目地址**: https://github.com/Bekaboo/dropbar.nvim

### 3. 模糊搜索

#### telescope.nvim
- **作用**: 模糊查找器
- **为什么使用**: 强大的文件、内容、符号搜索工具
- **项目地址**: https://github.com/nvim-telescope/telescope.nvim

#### telescope-fzf-native.nvim
- **作用**: Telescope 的 FZF 排序算法
- **为什么使用**: 提供更快的模糊匹配性能
- **项目地址**: https://github.com/nvim-telescope/telescope-fzf-native.nvim

#### telescope-frecency.nvim
- **作用**: 基于频率的文件排序
- **为什么使用**: 优先显示常用文件
- **项目地址**: https://github.com/nvim-telescope/telescope-frecency.nvim

#### telescope-live-grep-args.nvim
- **作用**: 带参数的 live grep
- **为什么使用**: 在搜索时传递额外的 grep 参数
- **项目地址**: https://github.com/nvim-telescope/telescope-live-grep-args.nvim

#### telescope-undo.nvim
- **作用**: 撤销历史浏览器
- **为什么使用**: 可视化查看和恢复撤销历史
- **项目地址**: https://github.com/debugloop/telescope-undo.nvim

#### telescope-zoxide
- **作用**: Zoxide 目录跳转集成
- **为什么使用**: 快速跳转到常用目录
- **项目地址**: https://github.com/jvgrootveld/telescope-zoxide

#### search.nvim
- **作用**: 搜索增强
- **为什么使用**: 提供更多搜索选项
- **项目地址**: https://github.com/ayamir/search.nvim

### 4. FZF 备选方案

#### fzf-lua
- **作用**: FZF 的 Lua 实现
- **为什么使用**: 作为 Telescope 的备选搜索后端
- **项目地址**: https://github.com/ibhagwan/fzf-lua

#### fzf
- **作用**: FZF 工具
- **为什么使用**: 为某些插件提供模糊搜索功能
- **项目地址**: https://github.com/junegunn/fzf

#### fzy-lua-native
- **作用**: FZY 算法的 Lua 实现
- **为什么使用**: 为 wilder.nvim 提供快速模糊匹配
- **项目地址**: https://github.com/romgrk/fzy-lua-native

### 5. 项目管理

#### project.nvim
- **作用**: 项目自动检测和管理
- **为什么使用**: 自动切换到项目根目录
- **项目地址**: https://github.com/ahmedkhalf/project.nvim

### 6. 复制增强

#### smartyank.nvim
- **作用**: 智能复制高亮
- **为什么使用**: 复制时短暂高亮复制的文本
- **项目地址**: https://github.com/ibhagwan/smartyank.nvim

### 7. 代码运行

#### sniprun
- **作用**: 代码片段运行器
- **为什么使用**: 快速运行选中的代码片段
- **项目地址**: https://github.com/michaelb/sniprun

### 8. 终端

#### toggleterm.nvim
- **作用**: 终端管理器
- **为什么使用**: 在 Neovim 中打开和管理终端
- **项目地址**: https://github.com/akinsho/toggleterm.nvim

### 9. 诊断列表

#### trouble.nvim
- **作用**: 诊断和错误列表
- **为什么使用**: 美观的诊断信息查看器
- **项目地址**: https://github.com/folke/trouble.nvim

### 10. 快捷键提示

#### which-key.nvim
- **作用**: 快捷键提示面板
- **为什么使用**: 显示可用的快捷键和命令
- **项目地址**: https://github.com/folke/which-key.nvim

### 11. 命令行增强

#### wilder.nvim
- **作用**: 命令行补全和美化
- **为什么使用**: 提供更好的命令行补全体验
- **项目地址**: https://github.com/gelguy/wilder.nvim

### 12. AI 聊天助手

#### codecompanion.nvim
- **作用**: AI 代码助手
- **为什么使用**: 与 AI 对话，辅助编程
- **项目地址**: https://github.com/olimorris/codecompanion.nvim

#### codecompanion-history.nvim
- **作用**: CodeCompanion 历史记录
- **为什么使用**: 保存和管理 AI 对话历史
- **项目地址**: https://github.com/ravitemer/codecompanion-history.nvim

### 13. 调试 (DAP)

#### nvim-dap
- **作用**: Debug Adapter Protocol 客户端
- **为什么使用**: 在 Neovim 中进行调试
- **项目地址**: https://github.com/mfussenegger/nvim-dap

#### nvim-dap-ui
- **作用**: DAP 的 UI 界面
- **为什么使用**: 提供可视化的调试界面
- **项目地址**: https://github.com/rcarriga/nvim-dap-ui

#### nvim-nio
- **作用**: 异步 IO 库
- **为什么使用**: nvim-dap-ui 的依赖
- **项目地址**: https://github.com/nvim-neotest/nvim-nio

---

## 📚 依赖库

### plenary.nvim
- **作用**: Lua 工具库
- **为什么使用**: 为多个插件提供通用功能
- **项目地址**: https://github.com/nvim-lua/plenary.nvim

---

## 📊 插件统计

- **总计**: 约 100 个插件
- **代码补全相关**: 25 个
- **编辑器功能**: 28 个
- **语言支持**: 8 个
- **UI 美化**: 14 个
- **工具类**: 24 个
- **依赖库**: 若干

---

## 🎯 设计理念

这个配置的插件选择遵循以下原则:

1. **模块化**: 按功能分类，便于管理和定制
2. **性能优先**: 使用延迟加载，减少启动时间
3. **现代化**: 优先选择 Lua 编写的插件
4. **功能完整**: 涵盖开发的各个方面
5. **可定制**: 易于添加、删除和配置插件

---

## 🔗 相关链接

- **配置仓库**: https://github.com/ayamir/nvimdots
- **Wiki 文档**: https://github.com/ayamir/nvimdots/wiki
- **插件详情**: https://github.com/ayamir/nvimdots/wiki/Plugins

---

*最后更新: 2025-11-30*

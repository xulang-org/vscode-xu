# Xu LSP（语言服务协议）

本扩展包含 LSP 客户端，服务端由外部 Xu SDK 提供。安装带有 `xu-lsp`
伴生工具的 SDK 后，`xu lsp` 通过 stdio 运行纯 Xu 实现的语言服务。
扩展包不包含编译器或服务端，构建扩展也不需要 Xu 源码。

```bash
# SDK 已安装且 xu 在 PATH 中（基于 stdio 的 JSON-RPC 2.0）
xu lsp

# 可选：在独立的 Xu 源码仓库中构建工具（需要该仓库的 bin/xu）
cd /path/to/xu
make xu-lsp
bin/xu-lsp
```

---

## 编辑器配置指南

### 1. VS Code / Cursor 配置

在 VS Code / Cursor 的 `settings.json` 中配置：

```json
{
  "xu.languageServerPath": "xu",
  "files.associations": {
    "*.xu": "xu"
  },
  "[xu]": {
    "editor.defaultFormatter": "xu-lang.xu-language"
  }
}
```

也可将 `xu.languageServerPath` 指向 `xu-lsp`（Windows 为 `xu-lsp.exe`）的绝对路径；
扩展会直接运行该工具。配置为编译器 `xu` 时，扩展会添加 `lsp` 参数。
修改路径后运行 **Xu: Restart Language Server**；启动失败时用
**Xu: Show Language Server Output** 查看输出。

若 `xu` 未在系统全局 `PATH` 中，请配置为本地绝对路径：

```json
{
  "xu.languageServerPath": "/path/to/xu/bin/xu"
}
```

### 2. Neovim 配置 (nvim-lspconfig)

```lua
local lspconfig = require('lspconfig')
local configs = require('lspconfig.configs')

if not configs.xulang then
  configs.xulang = {
    default_config = {
      cmd = { 'xu', 'lsp' },
      filetypes = { 'xu' },
      root_dir = lspconfig.util.root_pattern('xu.xun', '.git'),
      settings = {},
    },
  }
end

lspconfig.xulang.setup{}
```

### 3. Helix 编辑器配置 (`languages.toml`)

```toml
[[language]]
name = "xu"
scope = "source.xu"
injection-regex = "xu"
file-types = ["xu"]
roots = ["xu.xun", ".git"]
language-servers = [ "xu-lsp" ]

[language-server.xu-lsp]
command = "xu"
args = ["lsp"]
```

---

## 当前服务端能力与边界（扩展 v0.6.0 / Xu 0.19.0 / xu-lsp 0.4.0）

下述范围取决于所安装的 Xu 服务端。`xu-lsp` 通过 `xu check --diag-format=json`
与 `xu introspect` 接入编译器前端能力，并在无法语义解析时回退至声明扫描与文本匹配。

1. **实时语法与类型诊断**：
   - 监听文档生命周期（`textDocument/didOpen`、`textDocument/didChange`、`textDocument/didSave`、`textDocument/didClose`）
   - 将缓存的编辑内容写入临时 `.xu` 文件，调用 `xu check --diag-format=json`（按包头自动附加 `--lib`），读取诊断后清理临时文件，并推送 `textDocument/publishDiagnostics`
   - 支持 Pull 模式诊断接口 `textDocument/diagnostic`；该接口检查磁盘上的文件，未保存的编辑可能与推送诊断不同

2. **代码一键格式化（Document Formatting）**：
   - 协议接口：`textDocument/formatting`（快捷键 Shift+Option+F / Shift+Alt+F）
   - 使用 Xu 的 `#xu/format` 格式化当前文档

3. **符号跳转（Go to Definition）**：
   - 协议接口：`textDocument/definition`（快捷键 F12）
   - 优先调用 `xu introspect --def` 进行编译器前端语义跳转
   - 回退能力：**模块导入直达**（在 `#strings`、`#encoding/json` 等导入语句上按 F12 跳转到入口文件）、**模块成员跳转**（`pkg.member`）及**同目录声明匹配**

4. **富文本文档悬停提示（Hover Tooltips）**：
   - 协议接口：`textDocument/hover`（鼠标悬停）
   - 优先调用 `xu introspect --hover` 获取局部变量、字段、调用及类型签名，并合并当前文档中的前置 `//` 注释
   - 回退能力：内置原语与函数签名、`pkg.member` 模块成员声明及同目录用户自定义文档注释

5. **文档符号大纲（Document Symbols & Outline）**：
   - 协议接口：`textDocument/documentSymbol`（快捷键 Cmd+Shift+O / Ctrl+Shift+O）
   - 按当前文件的声明行提取函数、方法、结构体、枚举和常量；范围为声明行，不是完整函数体或类型体

6. **代码补全（Code Completion）**：
   - 协议接口：`textDocument/completion`（触发字符：`.`、`:`）
   - 优先调用 `xu introspect --complete` 提供基于编译器语义的补全（含 `.` 成员补全）
   - 回退能力：解析模块目录中的公开声明，以及关键字、内置函数和当前文件顶层声明

7. **函数签名提示（Signature Help）**：
   - 协议接口：`textDocument/signatureHelp`（触发字符：`(`、`,`）
   - 在函数或 `pkg.member` 调用参数位置显示完整签名并高亮当前激活参数，检索内置函数、导入模块、当前文件及同目录 `.xu` 文件

8. **工作区符号搜索（Workspace Symbols）**：
   - 协议接口：`workspace/symbol`（快捷键 Cmd+T / Ctrl+T）
   - 搜索已打开文档与工作区 `.xu` 文件中的顶层声明（跳过 `.git`/`bin`/`build`/`target`/`dist`/`node_modules`/`.cache`，并受最大深度 `6`、文件上限 `200`、符号上限 `100` 约束）

9. **代码操作与快速修复（Code Actions）**：
   - 协议接口：`textDocument/codeAction`
   - 提供快速修复：将报不可变错误的绑定升级为 `$name` 可变声明、将遗留 `or (` 错误处理迁移为 `>>> (`，以及文档格式化操作（`source.formatDocument`）

10. **内联参数名提示（Inlay Hints）**：
    - 协议接口：`textDocument/inlayHint`
    - 为当前文件中定义的本地函数调用插入参数名提示（`param:`；实参与形参同名时自动省略）

11. **当前文件及同目录引用查询（Find All References）**：
    - 协议接口：`textDocument/references`（快捷键 Shift+F12）
    - 按标识符边界匹配当前文件的缓存内容，以及从磁盘读取的同目录兄弟 `.xu` 文件；不递归搜索工作区，也不校验包名
    - 简单过滤 `//` 注释；不做作用域或符号身份解析，同名符号、字符串和块注释可能产生误匹配

12. **当前文件重命名（Rename Symbol）**：
    - 协议接口：`textDocument/prepareRename` 与 `textDocument/rename`（快捷键 F2）
    - 检查标识符格式并排除服务端关键字列表中的名称，对函数内局部符号限制在所在函数作用域内并跳过字符串与注释
    - 仅为当前文档 URI 生成 `WorkspaceEdit`，不会同步修改其他文件；跨文件符号请配合引用查询手动核对

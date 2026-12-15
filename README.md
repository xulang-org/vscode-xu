# Xu for VS Code

<p align="center"><img src="images/icon.png" alt="Xu" width="72" height="72"></p>

[English](README.md) · [简体中文](README.zh-CN.md)

Syntax highlighting and optional LSP client support for the **Xu** programming
language (`.xu`). TextMate grammar and basic editor configuration (comments,
brackets, auto-closing pairs) work independently of the external Xu compiler.

本扩展在独立 `vscode-xu` 仓库维护，打包无需 Xu 编译器源码。与 `xu` 放在
同一父目录时，Xu 的安装和打包入口会自动发现它；其他位置可通过
`XU_VSCODE_ROOT` 指定。扩展使用独立的 `package.json` 版本。

扩展内置 LSP **客户端**；语言服务由单独安装的 Xu SDK 提供，通过
`xu lsp` 启动。扩展包不包含编译器或服务端。在包含 Xu 子仓库的工作区中，
会自动检查 `xu/bin/xu`；其他位置请将 `xu` 加入 `PATH`，或设置
`xu.languageServerPath`。语法高亮和基础编辑器配置无需 SDK。诊断、格式化、
补全、跳转、悬停、大纲、引用查询及当前文件重命名的配置与能力边界见
[LSP.md](LSP.md)。

## Syntax highlighting

- Keywords (`src/xu/ast/kind.xu` `lookup_keyword` & parser extensions):
  - control: `fn if else for in while match xu select or as is let unsafe`
  - declarations: `struct enum chan map any`
  - modifiers: `pub extern` · other: `const`
  - Raw pointers: `*raw T` / `*raw mut T` / `*raw const T`
  - Inline assembly: `asm!("...")` / `asm("...")`
  - Compile tags: `$$freestanding`, `$$baremetal`, `$$linux`, `$$windows`, `$$arm64`, `$$x64` ...
  - Phase C mutability markers: `$name` (mutable binding), `$&` (mutable borrow)
  - legacy `mut` / `&mut` still highlighted (compiler compatibility period)
  - primitives & scalars: `int bool string f64 f32 i32 u32 i16 u16 i8 u8 u64 byte c_ptr` & C types
  - **not** keywords: `interface` `module` `import` `return` `break` `continue` `Ok` `Err`
- Functions: `fn name(` / `unsafe fn name(` / `fn (recv T) name(` / generics `fn f#T(`
- Strings: double-quoted `"..."` with `\n \t \r \\ \' \"`, `$$`, `$ident`;
  raw `` `...` `` (no escapes). Single quotes are not language strings.
- Numbers: decimal / float / hex / **binary** (`0b`) with `_` separators
- Comments: `//` and `/* … */`
- `@main` / `#path` / `#path as alias` / `alias #path`：`@`/`#` 与后面的名字/路径分属不同 scope（标点 vs 包名 vs 导入路径字符串色）
- `xu.` path segment (not spawn keyword)
- Builtins: `println` `eprintln` `str` `parse_int` `parse_float` `args`
  `read_file` … `assert` `close` plus atomic, volatile & freestanding `volatile_store` `volatile_load` `raise_irq` `atomic_load` …
- Operators（分 scope）:
  - 语句控制流 → `keyword.control.flow.xu`：`<<` return / `>>` throw / `>>>` 错误传播与处理 / `<<<` exit / 无操作数 `->` continue / `<-` break
  - 表达式移位 → `keyword.operator.bitwise.xu`：`<<` `>>`
  - 区间 → `keyword.operator.range.xu`：`a:b` 的 `:`（for 头 / 切片 `[]` / match 整数臂，半开 `[start, end)`）
  - channel → `keyword.operator.channel.xu`：`ch <- x` / `<-ch`

## Install

### Recommended — .vsix（Cursor / VS Code 都用这个）

符号链接在 Cursor 里经常不生效；请用真实安装：

```bash
cd vscode-xu
npm ci
npm run package
cursor --install-extension xu-language-*.vsix --force   # Cursor
code --install-extension xu-language-*.vsix --force     # VS Code
```

然后 *Developer: Reload Window*。右下角语言模式应为 **Xu**（可在设置里加 `"files.associations": { "*.xu": "xu" }`）。

### Option — symlink（仅 VS Code 开发用）

```bash
mkdir -p ~/.vscode/extensions
EXTENSION_VERSION=$(node -p "require('./package.json').version")
ln -sfn "$PWD" "$HOME/.vscode/extensions/xu-lang.xu-language-$EXTENSION_VERSION"
```

## Scope map

| `punctuation.definition.package.xu` | 行首 `@` |
| `entity.name.package.xu` | `@` 后包名 |
| `punctuation.definition.import.xu` | 行首 `#` |
| `string.unquoted.import.xu` | `#` 后导入路径 |
| `variable.other.import-alias.xu` | 导入别名 |
| `punctuation.definition.constraint.xu` | 粘连 `struct@` / `f#T` 的 `@`/`#` |
| `punctuation.definition.directive.xu` | 行首 `$$` 编译标签引导符 |
| `keyword.control.directive.xu` | 编译标签（如 `freestanding`, `linux`, `windows`） |
| `storage.modifier.raw.xu` | `*raw` 中的 `raw` 指针修饰符 |
| `support.function.asm.xu` | `asm!` / `asm` 内联汇编指令 |
| `keyword.control.flow.xu` | 语句 `<<`/`>>`/`<<<`；错误处理 `>>> (err) {}` / `>>>`；无操作数 `->`/`<-` |
| `keyword.operator.bitwise.xu` | 表达式移位 `<<` `>>` |
| `keyword.operator.range.xu` | `a:b` 区间（`for i in a:b`、`xs[lo:hi]`、match `0:13`） |
| `keyword.operator.channel.xu` | `ch <- x` / `<-ch` |
| `storage.type.xu` | `struct enum chan map any` |
| `storage.type.primitive.xu` | `int bool string f64 f32 i32 u32 i16 u16 i8 u8 u64 byte c_ptr` 等 |
| `support.function.builtin.xu` | language builtins（含 atomic、volatile 等） |
| `string.quoted.other.raw.xu` | raw `` `...` `` |

## License

MIT. Bundled dependencies retain their own licenses; full license texts and
upstream notices are included in [LICENSE](LICENSE).

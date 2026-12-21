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
补全、签名提示、跳转、悬停、文档与工作区符号、代码操作、内联参数提示、引用查询
及当前文件重命名的配置与能力边界见 [LSP.md](LSP.md)。

## Syntax highlighting

- Keywords (`src/xu/token/token.xu` `lookup_keyword` & parser extensions):
  - control: `fn if else for in while match xu select as is let unsafe` (plus `if const` / `for const` / `xu.scope`)
  - declarations: `struct enum union chan map any temp`
  - modifiers: `pub extern static` · other: `const`
  - Attributes: `@repr` `@align` `@packed` `@export` `@no_mangle` `@noreturn` `@section` `@panic_handler` `@weak` `@naked` `@interrupt` `@noinline` `@used` `@obligation` `@tap` `@arith` `@acquire` `@release` `@no_send` `@no_sync` `@layout` `@pcc` `@grad` `@custom_vjp` `@kernel` `@prototype` `@fields` `@tag` `@variants`
  - Compile-time queries (`0.19.0` / `0.19.2`): `@target_os`, `@target_arch`, `@target_profile`, `@target_chip`, `@target_bits`, `@target_vector_bits`, `@has_feature(...)`, `@has_cfg(...)`, plus `field_tag`/`field_get`/`field_get_mut`/`field_set` and enum reflection (`variant_count`, `variant_name`, `variant_payload_count`, `variant_disc`)
  - Explicit `=sink` in-place overwrite reuse (`0.19.2`): `dst = ~src`, `dst = src[lo:hi]`
  - Raw pointers: `*raw T` / `*raw mut T` / `*raw const T`
  - Inline assembly: `asm!("...")` / `asm("...")`
  - Compile tags (column 0): `$freestanding`, `$baremetal`, `$linux`, `$windows`, `$arm64`, `$x64`, negation (`$!hosted`), and `$cfg(name)`
  - Phase C mutability markers: `$name` (mutable binding), `$&` (mutable borrow), `[$]T` (mutable non-owning slice view), `$static` (extern mutable global)
  - `mut` remains for `*raw mut T` / `*mut T` and legacy compiler compatibility
  - primitives & scalars: `int bool string f64 f32 i64 i32 u32 i16 u16 i8 u8 u64 isize usize byte c_ptr`, SIMD vectors (`i32x4` `u32x4` `f32x4` `f64x2` `i64x2` `u8x16`), & C types (`c_char` `c_schar` `c_uchar` `c_short` `c_ushort` `c_int` `c_uint` `c_long` `c_ulong` `c_longlong` `c_ulonglong` `c_size` `c_ssize` `c_bool` `c_float` `c_double`)
  - **not** keywords: `let` `interface` `module` `import` `or` `return` `break` `continue` `Ok` `Err`
- Functions: `fn name(` / `unsafe fn name(` / `fn (recv T) name(` / generics `fn f#T(` / multi-param & `const` generics `fn make#T, const N: int(`
- Strings: double-quoted `"..."` with `\n \t \r \\ \' \" \$` escapes and `${ident}` interpolation (bare `$` is literal; `\${ident}` escapes interpolation);
  raw `` `...` `` (no escapes or interpolation). Single quotes are not language strings.
- Numbers: decimal / float / hex (`0x`) / **binary** (`0b`) with `_` separators and optional `u64` integer suffix (`0xffu64`, `0b1010u64`, `123u64`)
- Comments: `//` and `/* … */`
- `@main` / `@xu/lexer` / `@"domain/path"` & `#path` / `#path as alias` / `alias #path`：`@`/`#` 与后面的名字/路径分属不同 scope（标点 vs 包名 vs 导入路径字符串色）
- `xu.` path segment (not spawn keyword)
- Builtins (call position, non-member): `println` `eprintln` `str` `make_*` `parse_int` `parse_float` `args`
  `read_file` … `assert` `close` `exit`, compile-time queries (`sizeof` `alignof` `offsetof` `field_*` `variant_*` `static_assert`), FFI (`c_callback` `c_callback_free`), SIMD (`simd_*`), plus atomic, volatile & freestanding (`volatile_store` `volatile_load` `raise_irq` `atomic_load` …)
- Operators（分 scope）:
  - 语句控制流 → `keyword.control.flow.xu`：`<<` return / `>>` throw / `>>>` 错误传播与处理 / `<<<` exit / 无操作数 `->` continue / `<-` break
  - 表达式移位 → `keyword.operator.bitwise.xu`：`<<` `>>`
  - 区间 → `keyword.operator.range.xu`：`a:b` 的 `:`（for 头 / 切片 `[]` / match 整数臂，半开 `[start, end)`）
  - channel → `keyword.operator.channel.xu`：`ch <- x` / `<-ch`
  - clone / 交换等运算符 → `keyword.operator.xu`：`~` 显式深拷贝、`<->` 等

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

| `punctuation.definition.attribute.xu` | 属性引导符 `@`（如 `@naked`, `@repr`, `@grad`, `@kernel`, `@layout`, `@target_os`） |
| `entity.other.attribute-name.xu` | 属性名（`repr`, `align`, `packed`, `no_send`, `no_sync`, `layout`, `pcc`, `grad`, `custom_vjp`, `kernel` 等） |
| `support.constant.comptime.xu` | 编译期目标属性（`@target_os`, `@target_arch`, `@target_profile`, `@target_chip`, `@target_bits`, `@target_vector_bits`） |
| `punctuation.definition.package.xu` | 行首包声明 `@` |
| `entity.name.package.xu` | `@` 后包名（如 `xu/lexer` 或 `"domain/path"`） |
| `punctuation.definition.import.xu` | 行首 `#` |
| `string.unquoted.import.xu` | `#` 后导入路径 |
| `variable.other.import-alias.xu` | 导入别名 |
| `punctuation.definition.constraint.xu` | 粘连 `struct@` / `f#T` 的 `@`/`#` |
| `punctuation.definition.directive.xu` | 第 0 列编译标签引导符 `$` |
| `keyword.control.directive.xu` | 编译标签（如 `freestanding`, `!hosted`, `cfg(...)`） |
| `variable.other.interpolated.xu` | 双引号字符串 `${ident}` 插值标识符 |
| `storage.modifier.raw.xu` | `*raw` 中的 `raw` 指针修饰符 |
| `support.function.asm.xu` | `asm!` / `asm` 内联汇编指令 |
| `keyword.control.flow.xu` | 语句 `<<`/`>>`/`<<<`；错误处理 `>>> (err) {}` / `>>>`；无操作数 `->`/`<-` |
| `keyword.operator.bitwise.xu` | 表达式移位 `<<` `>>` |
| `keyword.operator.range.xu` | `a:b` 区间（`for i in a:b`、`xs[lo:hi]`、match `0:13`） |
| `keyword.operator.channel.xu` | `ch <- x` / `<-ch` |
| `storage.type.xu` | `struct enum union chan map any temp` |
| `storage.type.primitive.xu` | `int bool string f64 f32 i64 i32 u32 i16 u16 i8 u8 u64 isize usize byte c_ptr`、`i32x4`/`f32x4` 等 |
| `support.function.builtin.xu` | language builtins（含 `sizeof`/`static_assert`/`@has_feature`/`@has_cfg`/`simd_*`/`atomic_*`/`volatile_*` 等） |
| `string.quoted.other.raw.xu` | raw `` `...` `` |

## License

[Xu Commercial License 1.0](LICENSE) (free for personal, non-commercial, and evaluation use; commercial, production, and AI/ML training uses require a separate written commercial license — see [xulang.org](https://xulang.org)). Bundled dependencies retain their own licenses; full license texts and
upstream notices are included in [LICENSE](LICENSE).

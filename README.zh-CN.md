# Xu for VS Code

<p align="center"><img src="images/icon.png" alt="Xu" width="72" height="72"></p>

[English](README.md) · [简体中文](README.zh-CN.md)

为 **Xu** 编程语言（`.xu`）提供语法高亮与可选的 LSP 客户端支持。TextMate 语法及基础编辑器配置（注释、括号、自动闭合对）可独立于外部 Xu 编译器工作。

本扩展在独立 `vscode-xu` 仓库维护，打包无需 Xu 编译器源码。与 `xu` 放在同一父目录时，Xu 的安装和打包入口会自动发现它；其他位置可通过 `XU_VSCODE_ROOT` 指定。扩展使用独立的 `package.json` 版本。

扩展内置 LSP **客户端**；语言服务由单独安装的 Xu SDK 提供，通过 `xu lsp` 启动。扩展包不包含编译器或服务端。在包含 Xu 子仓库的工作区中，会自动检查 `xu/bin/xu`；其他位置请将 `xu` 加入 `PATH`，或设置 `xu.languageServerPath`。语法高亮和基础编辑器配置无需 SDK。诊断、格式化、补全、签名提示、跳转、悬停、文档与工作区符号、代码操作、内联参数提示、引用查询及当前文件重命名的配置与能力边界见 [LSP.md](LSP.md)。

## 语法高亮

- 关键字（`src/xu/token/token.xu` `lookup_keyword` 与解析器扩展）：
  - 控制流：`fn if else for in while match xu select as is let unsafe`（以及 `if const` / `for const` / `xu.scope`）
  - 声明：`struct enum union chan map any temp`
  - 修饰符：`pub extern static` · 其他：`const`
  - 属性：`@repr` `@align` `@packed` `@export` `@no_mangle` `@noreturn` `@section` `@panic_handler` `@weak` `@naked` `@interrupt` `@noinline` `@used` `@obligation` `@tap` `@arith` `@acquire` `@release` `@no_send` `@no_sync` `@layout` `@pcc` `@grad` `@custom_vjp` `@kernel` `@prototype` `@fields` `@tag` `@variants`
  - 编译期目标查询与反射（`0.19.0` / `0.19.2`）：`@target_os`、`@target_arch`、`@target_profile`、`@target_chip`、`@target_bits`、`@target_vector_bits`、`@has_feature(...)`、`@has_cfg(...)`，以及 `field_tag`/`field_get`/`field_get_mut`/`field_set` 与枚举反射（`variant_count`、`variant_name`、`variant_payload_count`、`variant_disc`）
  - 显式 `=sink` 原地覆盖复用（`0.19.2`）：`dst = ~src`、`dst = src[lo:hi]`
  - 原始指针：`*raw T` / `*raw mut T` / `*raw const T`
  - 内联汇编：`asm!("...")` / `asm("...")`
  - 编译标签（第 0 列）：`$freestanding`、`$baremetal`、`$linux`、`$windows`、`$arm64`、`$x64`、取反（`$!hosted`）以及 `$cfg(name)`
  - Phase C 可变性标记：`$name`（可变绑定）、`$&`（可变借用）、`[$]T`（可变非所有权切片视图）、`$static`（extern 可变全局）
  - `mut` 仍保留用于 `*raw mut T` / `*mut T` 及旧版编译器兼容
  - 原生类型与标量：`int bool string f64 f32 i64 i32 u32 i16 u16 i8 u8 u64 isize usize byte c_ptr`、SIMD 向量类型（`i32x4` `u32x4` `f32x4` `f64x2` `i64x2` `u8x16`）及 C 类型（`c_char` `c_schar` `c_uchar` `c_short` `c_ushort` `c_int` `c_uint` `c_long` `c_ulong` `c_longlong` `c_ulonglong` `c_size` `c_ssize` `c_bool` `c_float` `c_double`）
  - **非**关键字：`let` `interface` `module` `import` `or` `return` `break` `continue` `Ok` `Err`
- 函数：`fn name(` / `unsafe fn name(` / `fn (recv T) name(` / 泛型 `fn f#T(` / 多参数与 `const` 泛型 `fn make#T, const N: int(`
- 字符串：双引号 `"..."` 支持 `\n \t \r \\ \' \" \$` 转义与 `${ident}` 插值（孤立 `$` 按字面量处理；`\${ident}` 转义插值）；原始字符串 `` `...` ``（无转义与插值）。单引号不作为语言字符串。
- 数字：十进制 / 浮点数 / 十六进制（`0x`） / **二进制**（`0b`），支持 `_` 分隔符及可选 `u64` 整数后缀（`0xffu64`、`0b1010u64`、`123u64`）
- 注释：`//` 与 `/* … */`
- `@main` / `@xu/lexer` / `@"domain/path"` 与 `#path` / `#path as alias` / `alias #path`：`@`/`#` 与后面的名字/路径分属不同 scope（标点 vs 包名 vs 导入路径字符串色）
- `xu.` 路径段（非 spawn 关键字）
- 内置函数（调用位置、非成员）：`println` `eprintln` `str` `make_*` `parse_int` `parse_float` `args`
  `read_file` … `assert` `close` `exit`，编译期查询（`sizeof` `alignof` `offsetof` `field_*` `variant_*` `static_assert`），FFI（`c_callback` `c_callback_free`），SIMD（`simd_*`），以及原子、易失性与独立环境内置函数（`volatile_store` `volatile_load` `raise_irq` `atomic_load` …）
- 运算符（分 scope）：
  - 语句控制流 → `keyword.control.flow.xu`：`<<` return / `>>` throw / `>>>` 错误传播与处理 / `<<<` exit / 无操作数 `->` continue / `<-` break
  - 表达式移位 → `keyword.operator.bitwise.xu`：`<<` `>>`
  - 区间 → `keyword.operator.range.xu`：`a:b` 的 `:`（for 头 / 切片 `[]` / match 整数臂，半开 `[start, end)`）
  - channel → `keyword.operator.channel.xu`：`ch <- x` / `<-ch`
  - clone / 交换等运算符 → `keyword.operator.xu`：`~` 显式深拷贝、`<->` 等

## 安装

### 推荐方式 — .vsix（Cursor / VS Code 都用这个）

符号链接在 Cursor 里经常不生效；请用真实安装：

```bash
cd vscode-xu
npm ci
npm run package
cursor --install-extension xu-language-*.vsix --force   # Cursor
code --install-extension xu-language-*.vsix --force     # VS Code
```

然后执行 *Developer: Reload Window*。右下角语言模式应为 **Xu**（可在设置里加 `"files.associations": { "*.xu": "xu" }`）。

### 可选方式 — 符号链接（仅 VS Code 开发用）

```bash
mkdir -p ~/.vscode/extensions
EXTENSION_VERSION=$(node -p "require('./package.json').version")
ln -sfn "$PWD" "$HOME/.vscode/extensions/xu-lang.xu-language-$EXTENSION_VERSION"
```

## 作用域映射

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
| `support.function.builtin.xu` | 语言内置函数（含 `sizeof`/`static_assert`/`@has_feature`/`@has_cfg`/`simd_*`/`atomic_*`/`volatile_*` 等） |
| `string.quoted.other.raw.xu` | 原始字符串 `` `...` `` |

## 许可证

[Xu Commercial License 1.0](LICENSE) 商业授权协议（个人学习、非商业与评估用途免费；任何商业、企业、生产环境使用及 AI/ML 训练与数据挖掘均需获取书面商业授权，详见 [xulang.org](https://xulang.org)）。随附依赖保留各自许可证；完整许可证文本与上游声明见 [LICENSE](LICENSE)。

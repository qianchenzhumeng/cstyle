# CStyle

C/C++ 代码风格检查工具。

源： [https://github.com/alexmurray/cstyle](https://github.com/alexmurray/cstyle)

## 依赖

* python3
* python-clang

## 安装

    git clone http://gitlab.cloud.com/hardware-and-embedded-software/code-check-tool/cstyle.git
    cd cstyle
    pip3 install .
    pip install libclang
    pip install pyinstaller

### 打包独立的可执行程序

在 `cstyle` 文件夹下创建 `app` 目录，打开 `PowerShell` ，进入 `app` 目录，运行以下命令进行打包：

```powershell
pyinstaller -F --% ..\cstyle.py --add-data C:\Users\admin\AppData\Local\Programs\Python\Python310\Lib\site-packages\clang\native\libclang.dll;.
```

该命令会将 `libclang.dll` 库也打进去（注意，按实际情况修改 `libclang.dll` 的路径），否则执行的时候会找不到 `libclang.dll` 库。

生成的可执行文件 `cstyle.exe` 在 `app\dist` 目录内。

## 使用方法

`cstyle` supports a few command-line arguments:

 * `--generate-config` - Generate a sample configuration file
 * `--config` - Used to specify the path to the configuration file (See
   [Configuration](#configuration) below)

 * `--msg-template` - Used to specify the template string for outputting messages. This is specified as a Python new-style format string. This supports the following named arguments:

   * `file` - the path to the file
   * `line` - the line of the message
   * `column` - the column number of the identifier which the message concerns
   * `reason` - a human readable description of the message

   The default is `'{file}:{line}:{column}: {reason}'`

See `cstyle --help` for more details.

## 配置

CStyle is configured using a configuration file (a sample configuration can be
automatically generated with the `--generate-config` command-line
argument). This defaults to `~/.cstyle` but a particular configuration can be
specified using the `--config` command-line option.

The configuration file supports some basic options in the `Options` section:

 * `ignore_leading_underscores` - If set to `true` ignore any leading
   underscores in variable and function names - these will be stripped before
   checking for any possible `pointer_prefix` or name format etc.

 * `ignore_goto` - If set to `true`, will ignore all gotos - disables
   `prefer_goto` checking.

 * `prefer_goto` - If set to `true`, will warn when multiple `return` statements
   exist in a single function. However, if set to `false` will warn about *any*
   use of `goto` at all.

 * `pointer_prefix` - If a variable is a pointer, this prefix is checked to
   exist at the start of the variable name. To disable simply remove this
   configuration option from the configuration file.

 * `pointer_prefix_repeat` - If set to `true` (and `pointer_prefix` is set),
   then the `pointer_prefix` is expected to be repeated by the depth of the
   pointer. i.e. for the argument `char **ppArgv`, `pointer_prefix` should be
   set to `p` and `pointer_prefix_repeat` should be `true`.

 * `arrays_are_pointers` - If a variable is an array, treat it as a pointer for
   `pointer_prefix` and related checks.


Rules for naming variables are specified in the `Rules` section - these specify
a libclang kind and the associated regular expression to validate the name. For
instance, `var_decl` is used to specify the regular expression for all variable
declarations.

For more information on the various libclang kinds see the
[libclang documentation](http://clang.llvm.org/doxygen/group__CINDEX.html#gaaccc432245b4cd9f2d470913f9ef0013)
for the `CursorKind` type. NOTE: In the cstyle configuration file, each kind is
specified as lowercase without the `CXCursor_` prefix, with the CamelCase suffix
written in snake_case.

### 在 Keil 中集成 CStyle

按如下步骤进行配置：

- 点击 `Tools` 菜单，在弹出的窗口中新建菜单项：`cstyle !E`
- 在 `Command` 文本框中输入要调用的程序，即 `cstyle`
- 在 `Arguments` 文本框中输入传给 `cstyle` 的命令选项：`!E --config $PLint\rules.cstyle --msg-template "{file}({line},{column}): {reason}"`

- 勾选右侧的 `Run Minimized` 选项

在 Keil 工程所在的目录内创建 `Lint` 目录，将为 `cstyle` 编写的规则文件命名为 `rules.cstyle`，放到该目录内。

打开某个文件，点击 `Tools` 菜单，下拉菜单的最下面会出现 `cstyle` 条目，条目里面会显示当前打开的文件名，点击该条目开始对当前文件进行编码风格检查，检查的结果会显示在 `Build Output` 窗口内，点击输出条目，即可跳转到文件对应的位置。

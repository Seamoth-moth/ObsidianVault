
[Lecture 2: Shell Tools and Scripting (2020)](https://www.youtube.com/watch?v=kgII-YWo3Zw)
[Shell 工具和脚本 · the missing semester of your cs education](https://missing-semester-cn.github.io/2020/shell-tools/)

本讲目标： 变量 

foo=bar
echo $foo
空格很重要！ 
foo = bar 不可行，此处foo会被shell理解为指令 
$ + 变量 表示变量的具体内容

""保留特殊语法
'' 不保留

source 导入命令




$_ 返回上一个变量
!! 返回上一个指令
$1 表示第一个参数
$? 返回上一个指令的报错参数 error code
0 表示 true  1 表示 false


A  ||  B 若A为true则不执行B，否则执行B
A && B 若A为true则执行B，否则不执行B
A;B 总是执行B

$(方法名) 表示返回方法的结果

cat < (ls) <(ls ..)






![[shell tools.png]]

$0 name
$# 总参数
double $   process id

$@    all arguments
$file   file

2>

globbing:
ls \*.sh (search by preffixs)
ls project?
convert img.{png,jpg}  project{1,2}
project{a..j}

- 通配符 - 当你想要利用通配符进行匹配时，你可以分别使用 `?` 和 `*` 来匹配一个或任意个字符。例如，对于文件 `foo`, `foo1`, `foo2`, `foo10` 和 `bar`, `rm foo?` 这条命令会删除 `foo1` 和 `foo2` ，而 `rm foo*` 则会删除除了 `bar` 之外的所有文件。
- 花括号 `{}` - 当你有一系列的指令，其中包含一段公共子串时，可以用花括号来自动展开这些命令。这在批量移动或转换文件时非常方便。



use different languages :
#!/.... (directory) python


useful tools:

shellcheck
tldr 

find -name src -path  -type d

locate (command)
updatedb 
grep (search in files) -R (go through all directories) -u (dont igore hidden files)

为了实现这一点，很多类 UNIX 的系统都提供了 [`grep`](https://man7.org/linux/man-pages/man1/grep.1.html) 命令，它是用于对输入文本进行匹配的通用工具。它是一个非常重要的 shell 工具，我们会在后续的数据清理课程中深入的探讨它。

`grep` 有很多选项，这也使它成为一个非常全能的工具。其中我经常使用的有 `-C` ：获取查找结果的上下文（Context）；`-v` 将对结果进行反选（Invert），也就是输出不匹配的结果。举例来说， `grep -C 5` 会输出匹配结果前后五行。当需要搜索大量文件的时候，使用 `-R` 会递归地进入子目录并搜索所有的文本文件。

但是，我们有很多办法可以对 `grep -R` 进行改进，例如使其忽略 `.git` 文件夹，使用多 CPU 等等。

因此也出现了很多它的替代品，包括 [ack](https://beyondgrep.com/), [ag](https://github.com/ggreer/the_silver_searcher) 和 [rg](https://github.com/BurntSushi/ripgrep)。它们都特别好用，但是功能也都差不多，我比较常用的是 ripgrep (`rg`) ，因为它速度快，而且用法非常符合直觉。例子如下：






history / ctrl + R

tree :list directories
broot :same but more tidy 














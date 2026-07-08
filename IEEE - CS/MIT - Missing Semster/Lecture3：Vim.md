



[编辑器 (Vim) · the missing semester of your cs education](https://missing-semester-cn.github.io/2020/editors/)
[Lecture 3: Editors (vim) (2020)](https://www.youtube.com/watch?v=a6Q8Na575qc)

[Linux下vim的安装及其设置细节（建议收藏） - 知乎](https://zhuanlan.zhihu.com/p/98031976)


linux虚拟机访问路径\\wsl$\Ubuntu-22.04\







![[Pasted image 20251016102446.png]]

![[Pasted image 20251016102557.png]]








[精通 VIM ，此文就够了 - 知乎](https://zhuanlan.zhihu.com/p/68111471)
[dotfiles/vim/.vimrc at master · JJGO/dotfiles · GitHub](https://github.com/JJGO/dotfiles/blob/master/vim/.vimrc)
[dotfiles/vimrc at master · anishathalye/dotfiles · GitHub](https://github.com/anishathalye/dotfiles/blob/master/vimrc)
modes

normal -> insert mode  press key i
insert mode ->normal mode press escape

Ctrl -V <C-V> 

insert mode for inputting texts
R-  replace mode
selection:visual v visual -line  S-V    visual-block C-V
commmand-line mode  : 

- **正常模式**：在文件中四处移动光标进行修改
- **插入模式**：插入文本
- **替换模式**：替换文本
- **可视化模式**（一般，行，块）：选中文本块
- **命令模式**：用于执行命令

key rebinding 

command mode:
quit quit 
:w -write
:help :w
:q
:sp spilt windows


## 编辑

所有你需要用鼠标做的事， 你现在都可以用键盘：采用编辑命令和移动命令的组合来完成。 这就是 Vim 的界面开始看起来像一个程序语言的时候。Vim 的编辑命令也被称为 “动词”， 因为动词可以施动于名词。

- `i` 进入插入模式
    - 但是对于操纵/编辑文本，不单想用退格键完成
- `O` / `o` 在之上/之下插入行
- `d{移动命令}` 删除 {移动命令}
    - 例如，`dw` 删除词, `d$` 删除到行尾, `d0` 删除到行头。
- `c{移动命令}` 改变 {移动命令}
    - 例如，`cw` 改变词
    - 比如 `d{移动命令}` 再 `i`
- `x` 删除字符（等同于 `dl`）
- `s` 替换字符（等同于 `xi`）
- 可视化模式 + 操作
    - 选中文字, `d` 删除 或者 `c` 改变
- `u` 撤销, `<C-r>` 重做
- `y` 复制 / “yank” （其他一些命令比如 `d` 也会复制）
- `p` 粘贴
- 更多值得学习的: 比如 `~` 改变字符的大小写

normal mode

hjkl move 
interface programming language

Ctrl U & D g gg 
fo Fo  to To          find To
fw Fw tw Tw
fc  Fc tc Tc 

o O open new line 
u undo 
c change + motion
d delete +motion
dd / cc  affect the whole line
X dekete the character
R replace character
Ctrl R redo


y copying 
p pasting
yy copy the line 
yw copy the word 


count :
4j = jjjj

modifiers:
a- around i inside 
ci[
/ search





[Vim 从入门到精通](https://wsdjeg.net/vim-galore-zh-cn/)










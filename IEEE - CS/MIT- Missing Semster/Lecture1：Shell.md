
[课程概览与 shell · the missing semester of your cs education](https://missing-semester-cn.github.io/2020/course-shell/)


命令行
date
echo “Hello world” Hello\ world
spaces separate arguments
$PATH
遍历寻找指令 example: which echo

pwd: current path
cd: change directory

.  current directory
..: parent directory

ls: all the files in the current directory
ls + path

cd ~ go to home directory
cd - go back to the previous directory

指令 --help

ls -l
d directory
-rw-r--r--
owner /group owner/ elses
read write execute

for directories:
read: list the files inside it:
write: add remove files
execute: open it
cp :copy 旧地址 新地址
mv: move 旧地址 新地址
rm: remove
rmdir: remove directory(empty)
mkdir: make directory


man: manual  + 指令
Q to quit

"<" input 
">" output

echo hello > hello.txt
cat <hello.txt > hello2.txt
">" 覆盖
">>" 添加

"|"连接输入和输出
ls -l / | tail -n1


sudo = da as super
cd sys 
sudo echo 500 > brightness 不可行 本质上仍然是shell在执行
sudo su
exit
或者 echo 500 | sudo tee brightness

xdg-open  + files 

方括号在描述文档中属于可选项，应该删去。
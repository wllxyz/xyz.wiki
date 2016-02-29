#1. wll命令行工具使用  
##1.1 简单交互模式
如果命令行不带任何参数,则进入简单交互模式.  
简单交互模式下,接受如下子命令:  
grammar  --  输出当前接受的文法转换规则  
status   --  输出当前接受的源语言文法的LR状态表  
load     --  加载输入文件进行处理(解析/翻译)  
quit     --  退出交互循环  

##1.2 批处理模式
wll <文件1> ... <文件N>
将依次处理文件1,...,文件N.

最常见的情形是带两个参数, 参数1是xyz文法文件, 参数2是输入文件.
wll <xyz文法文件> <输入文件>

另外也可以有多个输入文件对应一个文法文件
wll <xyz文法文件> <输入文件1> ... <输入文件N>

wll的处理方式都是一致的.

#2. 使用示例
#2.1 第一个例子 hello-world
wll [hello.xyz](hello.xyz) [hello.in](hello.in) > [hello.out](hello.out)

#2.2 第二个例子 中缀表达式转换为后缀表达式
wll [expression.xyz](expression.xyz) [expression.in](expression.in) > [expression.out](expression.out)


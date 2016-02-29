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
wll [hello.xyz](hello-world/hello.xyz) [hello.in](hello-world/hello.in) > [hello.out](hello-world/hello.out)

#2.2 第二个例子 中缀表达式转换为后缀表达式
wll [expression.xyz](expression1/expression.xyz) [expression.in](expression1/expression.in) > [expression.out](expression1/expression.out)

#2.3 第三个例子 表达式翻译成虚拟机指令
wll [expression2.xyz](expression2/expression2.xyz) [expression2.in](expression2/expression2.in) > [expression2.out](expression2/expression2.out)

#2.4 第四个例子 cat命令
wll [cat.xyz](cat/cat.xyz) [cat.in](cat/cat.xyz) [cat.out](cat/cat.xyz)

#2.5 第五个例子 去除空格
wll [remove-spaces.xyz](remove-spaces/remove-spaces.xyz) [remove-spaces.in](remove-spaces/remove-spaces.in) > [remove-spaces.out](remove-spaces/remove-spaces.out)

#2.6 第六个例子 表达式求值
wll [expression-calculate.xyz](expression3/expression-calculate.xyz) [expression-calculate.in](expression3/expression-calculate.in) > [expression-calculate.out](expression3/expression-calculate.out)

#2.7 第七个例子 函数定义与求值
wll [function.xyz](function1/function.xyz) [function.in](function1/function.in) [function.out](function1/function.out)

#2.8 第八个例子 函数定义与求值(二)
wll [function.xyz](function2/function.xyz) [function.in](function2/function.in) [function.out](function2/function.out)

#2.9 第九个例子 pascal语言子集的编译器
wll [pl1.xyz](pl1/pl1.xyz) [pl1.in](pl1/pl1.in) > [pl1.out](pl1/pl1.out)

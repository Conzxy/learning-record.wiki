# Effect
从`stdin`读取实参列表并将这些实参作为命令行参数执行某个命令（默认是echo）。

# Usage
利用默认命令，可以实现**多行文本**和**单行文本**之间的转换。
* 多行 -> 单行
```shell
cat example.txt | xargs
```
* 单行 -> 多行
```shell
cat example.txt | xargs -n 1
# 默认是以空格和换行符进行分割，可以通过-d指定分隔符
```
## 与`find`的结合
路径名中可能含有空格，默认的分隔符会错误地解读它。`xargs`通过`-d`可以回避，但是需要路径名准备一个不易被误解的分隔符，这方面`find`提供了`-print0`选项将路径名用`0`拼接在一起，然后`xargs`通过`-0`选项分割，可以作为`find-xargs`的一种组合惯用法：
```shell
find . -name '*.sh' -print0 | xargs -0 grep echo
```
## 替换subshell的命令字符串内容（定制command）
通过`-I`选项可以用参数替换文本，实参列表需要用换行符分割
```shell
find . -name '*.cc' | xargs -I ^ bash -c "echo -ne '\ne ^: '; grep -e 'main(.*)' ^"
# -c: 第一个非选项字符串作为命令
```
这样就可以通过指定的参数替换命令行参数的内容并一一执行。可以用来替代使用`()`+`while`组合的等效写法：
```shell
cat args.txt | ( while read arg; do cat $arg; done ) 
```



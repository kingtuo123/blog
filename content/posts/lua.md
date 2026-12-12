---
title: "Lua 笔记"
date: "2026-10-08"
toc: true
draft: true
---


参考手册：
[Reference manuals](https://www.lua.org/manual/)


## 基本概念

保留字：

```text
and      break     do        else    elseif
end      false     goto      for     function
if       in        local     nil     not
or       repeat    return    then    true
until    while
```

注释：

```lua
-- 单行注释

--[[
    多行注释
--]]
```

全局变量：

```text
无须声明即可使用
当使用未经初始化的全局变量时，得到的结果是 nil
当把 nil 赋值给全局变量时，lua 会回收该全局变量
```

类型和值：

```text
Lua 语言是一种动态类型语言，在这种语言中没有类型定义，每个值都带有其自身的类型信息
Lua 语言中有 8 种基本类型：
nil（空）、
boolean（布尔）、
number（数值）、
string（ 字 符 串 ） 、
userdata（ ⽤ 户 数 据 ）、
function（ 函 数 ）、
thread（ 线 程 ）
table（表）
```

```bash-session
> type(nil)
nil
> type(true)
boolean
> type(10.4*3)
number
> type("hello world")
string
> type(io.stdin)
userdata
> type(print)
function
> type(type)
function
> type({})
table
> type(type(X))
string
```

> 为什么 `type(type)` 是 `function` 不是 `thread` ？


独立解释器：

不需要显式地调用 Lua 语言解释器也可以直接运行Lua 脚本

```lua
#!/usr/bin/lua
```

或

```lua
#!/usr/bin/env lua
```


命令行参数：

```lua
#!/usr/bin/lua
print("arg[0] = " .. arg[0])
print("arg[1] = " .. arg[1])
print("arg[2] = " .. arg[2])
```

```bash-session
$ ./test.lua hello world
arg[0] = ./test.lua
arg[1] = hello
arg[2] = world
```



## 数值

整型值和浮点型值的类型都是"number"

```bash-session
> type(3)
number
> type(3.0)
number
```

区分整型值和浮点型值

```bash-session
> math.type(3)
integer
> math.type(3.0)
float
```

支持以 `0x` 开头的十六进制常量，包括浮点数

```bash-session
> 0xff
255
> 0x0.5
0.3125
```

算术运算：

Lua 5.3 引入了新的除法，称为 `floor` 除法的新算术运算符 `//`

`floor` 除法会对得到的商向负无穷取整，从而保证结果是一个整数

```bash-session
> 9 // 2
4
> -9 // 2
-5
```

关系运算

返回结果都是 Boolean 类型

```text
<    >    <=    >=    ==    ~=
                      等于  不等于
```

数学库

Lua 语言提供了标准数学库 math

随机数发⽣器 math.random
取整函数 

```text
math.abs(x)                 绝对值 math.abs(-3) -> 3
math.acos(x)                反余弦 math.acos(1) -> 0.0
math.asin(x)                反正弦 math.asin(1) -> 1.570796...
math.atan(y [, x])          反正切；给 x 时相当于 atan2(y, x)；math.atan(1) -> pi/4
math.ceil(x)                向上取整 math.ceil(3.2) -> 4
math.cos(x)                 余弦 math.cos(0) -> 1.0
math.deg(x)                 弧度转角度 math.deg(math.pi) -> 180.0
math.exp(x)                 自然指数 e^x，math.exp(1) -> 2.718...
math.floor(x)               向下取整 math.floor(3.8) -> 3
math.fmod(x, y)             取余，余数符号随 x，math.fmod(-5, 3) -> -2.0
math.log(x [, base])        对数；省略 base 为自然对数，math.log(100, 10) -> 2.0
math.max(x, ...)            返回最大值，math.max(1, 5, 3) -> 5
math.min(x, ...)            返回最小值，math.min(1, 5, 3) -> 1
math.modf(x)                返回整数部分和小数部分，math.modf(3.7) -> 3.0, 0.7
math.rad(x)                 角度转弧度，math.rad(180) -> pi
math.random([m [, n]])      随机数：无参返回 [0,1) 浮点；random(n) 返回 [1,n]；random(m,n) 返回 [m,n]，math.random(1, 6)
math.randomseed([x [, y]])  设置随机种子；5.4 无参时自动生成并返回种子分量，math.randomseed(123)
math.sin(x)                 正弦，math.sin(math.pi/2) -> 1.0
math.sqrt(x)                平方根，math.sqrt(9) -> 3.0
math.tan(x)                 正切，math.tan(math.pi/4) -> 1.0
math.tointeger(x)           尝试转成整数，不能转返回 nil，math.tointeger(3.0) -> 3
math.type(x)                返回 "integer"、"float" 或 nil，math.type(3) -> "integer"
math.ult(m, n)              按无符号整数比较 m < n，math.ult(0, -1) -> true
math.huge                   无穷大，math.huge > 1e308 -> true
math.pi                     圆周率 π，3.1415926535898
math.maxinteger             最大整数值，通常 64 位下为 9223372036854775807
math.mininteger             最小整数值，通常 64 位下为 -9223372036854775808
```


表示范围：skip

算术运算符

```text
+   加法        数值相加，3 + 2 → 5
-   减法/负号   二元为相减，一元为取负，5 - 2 → 3；-x
*   乘法        数值相乘，3 * 4 → 12
/   浮点除法    结果总是浮点数，7 / 2 → 3.5
//  整除        向下取整的除法，7 // 2 → 3；-7 // 2 → -4
%   取模        余数，结果符号与除数一致，7 % 3 → 1；-5 % 3 → 1
^   幂          乘方，右结合，2 ^ 3 → 8
```

位运算符

```text
&	按位与	两个整数逐位与	5 & 3 → 1
|	按位或	两个整数逐位或
~	按位异或（二元）	两个整数逐位异或	5 ~ 3 → 6
~	按位取反（一元）	对整数逐位取反	~0 → -1
<<	左移	左移指定位数	1 << 3 → 8
>>	右移	逻辑右移	8 >> 2 → 2
```

逻辑运算符

```text
and    or    not
```

其他运算符

```text
..	字符串连接	连接两个字符串或数字，右结合	"a" .. "b" → "ab"
#	长度	返回字符串字节数或表的序列长度	#"abc" → 3；#{1,2,3} → 3
=	赋值符号	用于赋值语句，不是表达式运算符	x = 10
```

补充说明

```text
Lua 没有 +=、-=、*= 等复合赋值运算符。
Lua 没有 ++、-- 自增自减运算符（-- 是注释符号）。
Lua 没有 ?: 条件运算符，通常用 and / or 模拟。
位运算符仅适用于整数，浮点数会报错；算术运算符中 / 总是产生浮点数，// 产生整数（若操作数都是整数）。
```


## 字符串

可以使⽤长度操作符（length operator）（#）获取字符串的长度：

```bash-session
> #"hello world"
11
> a = "hello world"
> print(#a)
11
```

可以使用连接操作符 `..`（两个点）来进行字符串连接。

```bash-session
> a = "hello"
> b = "world"
> print(a .. b)
helloworld
```

字符串常量：

长字符串/多行字符串

可以使用一对双方括号来声明长字符串/多行字符串常量

```lua
a=[[
say
hello
world
]]
```

强制类型转换

Lua 语言在运行时提供了数值与字符串之间的自动转换。

```bash-session
> print(10 .. 20)
1020
> print("10" + 1)
11
```

如果需要显示地将一个字符串转换成数值，那么可以使用函数 tonumber

调用函数 tostring 可以将数值转换成字符串

字符串标准库

字符串是不可变值，所有 string 库函数都返回新字符串，不会修改原字符串。

```text
string.byte(s [, i [, j]])	返回 s[i] 到 s[j] 的字节值（整数），默认 i=1, j=i	string.byte("ABC", 1, 2) → 65, 66
string.char(...)	将整数转换成对应字符并连接成字符串	string.char(65, 66, 67) → "ABC"
string.dump(function [, strip])	返回函数的二进制表示，可被 load 加载	string.dump(function() return 1 end)
string.find(s, pattern [, init [, plain]])	在 s 中查找模式，返回起始和结束位置；未找到返回 nil	string.find("hello", "ll") → 3, 4
string.format(formatstring, ...)	按格式串格式化并返回新字符串，类似 printf	string.format("%d %s", 10, "x") → "10 x"
string.gmatch(s, pattern)	返回迭代器，用于遍历 s 中所有匹配模式的子串	for w in string.gmatch("a b", "%a+") do print(w) end
string.gsub(s, pattern, repl [, n])	替换匹配模式的部分，返回新字符串和替换次数	string.gsub("hello", "l", "L") → "heLLo", 2
string.len(s)	返回字符串长度（字节数）	string.len("abc") → 3
string.lower(s)	返回转小写后的副本	string.lower("AbC") → "abc"
string.match(s, pattern [, init])	返回第一个匹配模式的捕获或整个匹配；未匹配返回 nil	string.match("hello 123", "%d+") → "123"
string.pack(fmt, v1, ...)	按二进制格式打包并返回二进制字符串	string.pack("i4", 123)
string.packsize(fmt)	返回按格式打包所需的字节数	string.packsize("i4") → 4
string.rep(s, n [, sep])	返回 s 重复 n 次的字符串，可插入分隔符 sep	string.rep("ab", 3, "-") → "ab-ab-ab"
string.reverse(s)	返回字符串反转后的副本	string.reverse("abc") → "cba"
string.sub(s, i [, j])	返回子串 s[i..j]，支持负数索引	string.sub("hello", 2, 4) → "ell"
string.unpack(fmt, s [, pos])	按二进制格式从 s 解包值，返回解包值和下一个位置	local v, pos = string.unpack("i4", s)
string.upper(s)	返回转大写后的副本	string.upper("AbC") → "ABC"
```




## 表

创建 table：

```bash-session
> a = {}
> k = "x"
> a[k] = 10
> a[20] = "great"

> a["x"]
10
> k = 20
> a[k]
great
```

对于一个表而言，当程序中不再有指向它的引用时，垃圾收集器会最终删除这个表并重用其占用的内存。

表索引

数组索引按照惯例是从 1 开始的

对于中间存在空洞（nil值）的列表而言，序列长度操作符 `#` 是不可靠的

多数情况下使用长度操作符是安全的，在确实需要处理存在空洞的列表时，应该将列表的长度显式地保存起来。

```bash-session
> a = {}
> a[1] = "a"
> a[3] = "c"
> {{< text fg="foreground" >}}#a{{< /text >}}
1
```

```bash-session
> a = {"a", "b", "c"}
> a[2] = nil
> {{< text fg="foreground" >}}#a{{< /text >}}
3
```

遍历表：

使用 pairs 迭代器，遍历所有键值，

```lua
t = {11, a=22, c=33, 44}

for k, v in pairs(t) do
    print(k, v)
end
```
输出（键值顺序不定）

```bash-session{ nonebg=true }
1	11
2	44
c	33
a	22
```

使用 ipairs 仅遍历数字键值（数组部分）

```lua
t = {11, a=22, c=33, 44}

for k, v in ipairs(t) do
    print(k, v)
end
```

```bash-session{ nonebg=true }
1	11
2	44
```

需要遍历全部数据（包括字符串键） → 用 pairs

处理数组/列表，且需要保证顺序 → 用 ipairs

数组中有 nil 空洞 → 用 pairs（ipairs 会提前中断）



安全访问：skip



表标准库

table.move（a,f,e,t），调用
该函数可以将表a中从索引f到e的元素（包含索引f和索引e对应的元素本⾝）移动到位
置t上。例如，如下代码可以在列表a的开头插入一个元素：

```lua
table.move(a, 1, #a, 2)
a[1] = newElement
```

如下的代码可以删除第一个元素：

```lua
table.move(a, 2, #a, 1)
a[#a] = nil
```

移动（move）实际上是将一个值从一个地⽅拷贝
（copy）到另一个地方。因此，像上面的例子一样，我们必须在移动后显式地把最后一个元素删除。


```text
table.concat(list [, sep [, i [, j]]])	将 list 中从 i 到 j 的元素连接成字符串，用 sep 分隔。默认 i=1，j=#list，sep=""。	table.concat({"a","b","c"}, "-") → "a-b-c"
table.insert(list, [pos,] value)	在 list 的位置 pos 插入 value，并后移后续元素。省略 pos 时追加到末尾。	local t={1,2}; table.insert(t, 3) → t={1,2,3}
table.insert(t, 1, 0) → t={0,1,2,3}
table.move(a1, f, e, t [, a2])	将 a1[f..e] 的元素复制到 a2[t..]（a2 默认与 a1 相同）。自动处理重叠区域，返回目标表 a2。	local a={1,2,3}; table.move(a, 1, 3, 2, {}) → 返回 {1,2,3}
table.pack(...)	将所有参数打包成一个新表，并在字段 n 中记录参数个数。	local t = table.pack(1, "a", true)
t.n == 3，t[1]==1，t[2]=="a"
table.remove(list [, pos])	删除 list 中位置 pos 的元素，并前移后续元素。返回被删除的元素。省略 pos 时删除最后一个元素。	local t={1,2,3}; local v=table.remove(t, 2) → v=2，t={1,3}
table.sort(list [, comp])	就地对 list 排序。可选参数 comp 为比较函数，comp(a,b) 返回 true 表示 a 应排在 b 前。	local t={3,1,2}; table.sort(t) → t={1,2,3}
table.unpack(list [, i [, j]])	返回 list[i..j] 的多个值。默认 i=1，j=#list。	table.unpack({10,20,30}) → 10, 20, 30
```





## 函数


```lua
function add(a, b)
    return a + b
end
```

多返回值：

使用多重赋值

```lua
function square(a, b)
    return a*a, b*b
end
s, e = square(2, 3)
print(s, e)    --> 4    9
```

可变长参数函数：

参数列表中的三个点（...）表示该函数的参数是可变长的。

当函数要访问这些参数时仍需用到三个点，但不同的是此时这三个点是作为一个表达式来使用的

```lua
function add(...)
    local s = 0
    for _, v in ipairs({...}) do    -- ipairs 的参数类型必须是 table，所以要用 { }
        s = s + v
    end
    return s
end

print(add(1, 2, 3, 4, 5))    --> 15
```

```lua
function add(...)
    print({...})             --> table: 0x55af8ccc5e60
    print(...)               --> 1	2	3	4	5
    print(type(...))         --> number
    a, b, c = ...
    print(a, b, c)           --> 1	2	3
end

print(add(1, 2, 3, 4, 5))
```




## 输⼊输出

函数 io.input 和函数 io.output 可以用于改变当前的输入输出流。

作为原则，应该只在“用后即弃”的代码或调试代码中使用函数 print；当需要完全控制输出时，应该使用 io.write。

io.write 可以使用多个参数，因此应该避免使用 io.write(a .. b .. c)，
应该调用 io.write(a, b, c)，
后者可以用更少的资源达到同样的效果，并且可以避免更多的连接动作。

```bash-session
> io.write("hello ", "world\n")
hello world
file (0x7f452c97d5c0)
```

file (0x7f452c97d5c0) 表示：io.write 的返回值是它写入的那个文件对象（即默认输出文件 io.stdout，标准输出文件句柄）。

函数 io.read 可以从当前输入流中读取字符串，其参数决定了要读取的数据：

```text
a    读取整个文件
l    读取下一行（丢弃换行符）
L    读取下一行（保留换行符）
n    读取一个数值
num  以字符串读取 num 个字符
```


### 简单 I/O 模型

```lua
io.input(filename)     -- 以只读模式打开文件，并设为当前输入流
io.output(filename)    -- 同理，设为当前输出流
a = io.read("a")       -- 读取整个文件
io.write(a, b, c)      -- 推荐：少资源、避免拼接
io.write(a .. b .. c)  -- 不推荐
```

`io.read` 参数：

```text
a    读取整个文件
l    读取下一行（丢弃换行符）
L    读取下一行（保留换行符）
n    读取一个数值
num  以字符串读取 num 个字符
```

> `print` 会自动调用 `tostring`，`io.write` 不调用 `tostring` 且只接受 `string` 和 `number` 参数。

`io.line()`

```lua
local count = 0
for line in io.lines() do
  count = count + 1
  io.write(string.format("%6d  ", count), line, "\n")
end
```

### 完整I/O模型

#### 流的方法

```lua
local f = assert(io.open(filename, "r"))
local t = f:read("a")
f:close()
```

典型检查方式是 assert，失败时错误信息作为第二参数传入并被展示：

```lua
local f = assert(io.open(filename, mode))
```

#### 预定义句柄与模型混用

预定义三个 C 流句柄：io.stdin、io.stdout、io.stderr。

```lua
io.stderr:write(message)   -- 直接写标准错误流
```

```lua
local temp = io.input()      -- 保存当前输入流
io.input("newinput")         -- 打开一个新的当前输入流
-- 对新的输入流进行某些操作
io.input():close()           -- 关闭当前流
io.input(temp)               -- 恢复此前的当前输入流
```

#### 等同

```lua
io.read(args)   -- 即 io.input():read(args)  的简写
io.write(args)  -- 即 io.output():write(args) 的简写
```



## 第八章

略...






## 闭包

函数是第一类值：函数和数字、字符串一样，可以：

- 保存到全局变量、局部变量或表字段中；
- 作为参数传给其他函数；
- 作为其他函数的返回值。

语法：

```lua
foo = function (x) ... end
```

语法糖的形式：

```lua
function foo (x) ... end
```


以函数为参数的函数称为高阶函数。典型例子是 table.sort 的排序函数：

```lua
network = {
  {name = "grauna",  IP = "210.26.30.34"},
  {name = "arraial", IP = "210.26.30.23"},
  {name = "lua",     IP = "210.26.23.12"},
  {name = "derain",  IP = "210.26.23.20"},
}

table.sort(network, function (a, b)
  return a.name > b.name
end)
```

局部递归函数的坑：

```lua
local fact = function (n)
  if n == 0 then return 1
  else return n * fact(n - 1)   -- 这里的 fact 是全局的！
  end
end
```

原因：执行 `local fact = function ... end` 时，局部变量 `fact` 还没有进入作用域，函数体里的 `fact` 会解析为全局变量。

正确写法一，先定义局部变量再定义函数：

```lua
local fact
fact = function (n)
  if n == 0 then return 1
  else return n * fact(n - 1)
  end
end
```


正确写法二，使用局部函数语法糖：


```lua
local function fact (n)
  if n == 0 then return 1
  else return n * fact(n - 1)
  end
end
```

间接递归，如果两个函数互相调用，需要前向声明：

```lua
local f

local function g ()
  f()
end

function f ()
  g()
end
```


词法定界

词法定界（lexical scoping）：内层函数可以访问外层函数的所有局部变量。这种可见性由代码的静态嵌套结构决定，而不是由运行时调用栈决定。

例如：

```lua
function sortbygrade (names, grades)
  table.sort(names, function (n1, n2)
    return grades[n1] > grades[n2]
  end)
end
```

匿名比较函数访问了外层函数的参数 grades。grades 既不是全局变量，也不是匿名函数自己的局部变量，而是**非局部变量**，Lua 中也称为上值（upvalue）。


闭包的关键：函数可以“逃逸”


```lua
function newCounter ()
  local count = 0
  return function ()
    count = count + 1
    return count
  end
end
```

调用：

```lua
c1 = newCounter()
print(c1())   --> 1
print(c1())   --> 2

c2 = newCounter()
print(c2())   --> 1
print(c1())   --> 3
print(c2())   --> 2
```

> 闭包 = 函数 + 能够使该函数正确访问非局部变量（上值）所需的其他机制。

从技术上讲，Lua 中只有闭包而没有 “函数”，函数本身只是闭包的一种原型；
上值集合为空的闭包，在行为和用途上等价于通俗意义上的 "普通函数"，但它仍是闭包。

**闭包的典型用途**

沙盒：

```lua
do
  local oldOpen = io.open
  local access_OK = function (filename, mode)
    -- 检查 filename 和 mode 是否允许访问
  end

  io.open = function (filename, mode)
    if access_OK(filename, mode) then
      return oldOpen(filename, mode)
    else
      return nil, "access denied"
    end
  end
end
```

`oldOpen` 是一个 upvalue。

upvalue 里的 “up” 可以理解为“往上一层找”。函数内部定义的变量是它自己的局部变量；只有被更内层的函数引用时，它才会成为那个内层函数的上值。

> 只有 f 真正引用的外层局部变量，才会成为 f 的上值。
> 没有被引用的外层变量，不会被捕获。


查看函数原型中列出的 upvalue 列表：

```bash-session
$ luac -l -l yourfile.lua
```


**槽**

在 Lua 里把变量理解成“槽”（slot），核心意思是：变量本身不直接持有值，它只是一个“存放引用的位置/格子”，真正的值放在别处，变量槽里装的是指向那个值的引用（对于表、函数、线程、userdata 等引用类型）。

闭包捕获的是“槽”，不是“值”

```lua
local fs = {}
for i = 1, 3 do
  fs[i] = function() return i end
end
print(fs[1](), fs[2](), fs[3]())  -- 1 2 3（Lua 5.1/5.2 常见行为）
```

```lua
local fs = {}
local i = 1
while i <= 3 do
  fs[i] = function() return i end
  i = i + 1
end
print(fs[1](), fs[2](), fs[3]())  -- 4 4 4
```

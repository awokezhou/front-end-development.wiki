# Javascript函数表达式和闭包
在Javascript中定义函数有两种方式，一种是函数声明，另一种就是函数表达式。函数声明如下
```js
function getSysTime(arg0, arg1) {
    ......
}
```
以上代码使用关键字`function`声明了一个名为`getSysTime`的函数，通过使用函数的名字就可以调用该函数。
```js
var time = getSysTime(arg0, arg1)
function getSysTime(arg0, arg1) {
    ......
}
```
注意以上写法，Javascript中具有**函数声明提升**的特性，即代码执行过程中会先加载函数的声明，后执行调用。

## 函数表达式
函数表达式的写法有多种，常见的一种写法如下
```js
var createSysTime = function(arg0, arg1) {
    ......
}
```
这种写法创建一个函数并赋值给一个变量，这叫做匿名函数。匿名函数不具备函数声明提升的特性，在使用前必须先定义。

另一种写法是作为一个函数的返回值
```js
funcion createTimeWrappper(arg0, arg1) {
    ......
    return function() {
        arg0...
        arg1...
        ......
    }
}
```

## 闭包
闭包是Javascript的特性，指的是有权访问另一个函数作用域中的变量的函数，如前面函数表达式中的第二种写法，就是在函数createTimeWrapper()中又创建了一个匿名函数，该函数可以访问到外部函数的arg0和arg1两个变量，即使是函数已经返回。

其原理是Javascript的作用域链，一个全局定义的函数，在其内部有两个作用域，第一是函数内部本身，第二是window，在该函数返回后，作用域链就消失了。匿名函数的作用域链，在函数返回后，因为是被赋值到一个变量，所以函数的内存并没有消失，其作用域链仍然存在，所以可以在其他地方访问到外部函数的变量。
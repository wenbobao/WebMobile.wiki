# 条件判断语句

## if...else 语句

```
if (condition_1) {
  statement_1;
}
[else if (condition_2) {
  statement_2;
}]
...
[else if (condition_n_1) {
  statement_n_1;
}]
[else {
  statement_n;
}]
```

## switch 语句

```
switch (fruittype) {
   case "Oranges":
      document.write("Oranges are $0.59 a pound.<br>");
      break;
   case "Apples":
      document.write("Apples are $0.32 a pound.<br>");
      break;
   case "Bananas":
      document.write("Bananas are $0.48 a pound.<br>");
      break;
   case "Cherries":
      document.write("Cherries are $3.00 a pound.<br>");
      break;
   case "Mangoes":
   case "Papayas":
      document.write("Mangoes and papayas are $2.79 a pound.<br>");
      break;
   default:
      document.write("Sorry, we are out of " + fruittype + ".<br>");
}
document.write("Is there anything else you'd like?<br>");
```
# 循环语句

## for 语句
for 反复循环直到一个特定的条件计算为假

## do...while 语句
```
do {
   i += 1;
   document.write(i);
} while (i < 5);
```

## while 语句
```
n = 0;
x = 0;
while (n < 3) {
   n++;
   x += n;
}
```

## 标签语句
标签语句提供一种使你同一程序的在另一处找到它的标识。例如，你可以用一个标签来识别一个循环，并用break或continue语句来说明一个程序是否要中断这个循环或是继续执行。如下所示：markLoop这个标签定义了一个while循环。
```
markLoop:
while (theMark == true) {
   doSomething();
}
```

## 中断语句
使用中断语句终止循环、开关或与标签语句连接。
* 当你使用没有带标签语句的中断语句（break）时，while，do-while，for或者switch封闭的内部语句将立即终止，并转移到后面的语句执行。
* 当你使用带有标签语句的中断语句（break）时，将终止在特定的标签语句。
```
for (i = 0; i < a.length; i++) {
   if (a[i] == theValue)
      break;
}
```

```
var x = 0;
var z = 0
labelCancelLoops: while (true) {
    console.log("Outer loops: " + x);
    x += 1;
    z = 1;
    while (true) {
        console.log("Inner loops: " + z);
        z += 1;
        if (z === 10 && x === 10) {
            break labelCancelLoops;
        } else if (z === 10) {
            break;
        }
    }
}
```

## 连续语句
连续语句用于重新开始 while, do-while, for语句，或者标签语句（label statement）。

* 当你使用没有带标签语句的连续语句（continue Statement）时，将在当前的while，do-while或者for循环体封闭的内部语句中止执行，然后进入下一次循环继续执行。与中断语句（break Statement）相比，连续语句不会把整个循环终止。在while循环里，将跳回条件判断（condition）；在for循环里，则跳回累计表达式（increment-expression）。
* 当你使用带有标签语句的连续语句时，用于识别循环体中的标签语句。

```
i = 0;
n = 0;
while (i < 5) {
   i++;
   if (i == 3)
      continue;
   n += i;
}
```

```
checkiandj :
   while (i < 4) {
      document.write(i + "<br/>");
      i += 1;
      checkj :
         while (j > 4) {
            document.write(j + "<br/>");
            j -= 1;
            if ((j % 2) == 0)
               continue checkj;
            document.write(j + " is odd.<br/>");
         }
      document.write("i = " + i + "<br/>");
      document.write("j = " + j + "<br/>");
   }
```

# 对象操作语句
JavaScript 用 for...in, for each...in和 with语句来操作对象。

## for...in 语句
for...in 语句迭代一个指定的变量去遍历这个对象的属性，每个属性，

## for each...in 语句
使用ES6中新的 for...of 语句来代替。

# 异常处理
可以用 throw 语句抛出一个异常并且用 try...catch 语句捕获处理它。

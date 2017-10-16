## CSS 规则
CSS 规则由两个主要的部分构成：选择器，以及一条或多条声明:
![](http://www.runoob.com/images/selector.gif)
1. 选择器: 需要修改样式的HTML元素
2. 属性: 设置的样式属性

## CSS 实例
CSS声明总是以分号`;`结束，声明组以大括号`{}`扩起来。
```
p
{
color:red;
text-align:center;
}
```

## CSS 注释
CSS注释以 `/*` 开始, 以 `*/` 结束, 实例如下:
```
/*这是个注释*/
p
{
text-align:center;
/*这是另一个注释*/
color:black;
font-family:arial;
}
``` 

## 完整实例
```
<html>
<head>
<style>
body {background-color:tan;}
h1   {color:maroon;font-size:20pt;}
hr   {color:navy;}
p    {font-size:11pt;margin-left:15px;}
a:link    {color:green;}
a:visited {color:yellow;}
a:hover   {color:black;}
a:active  {color:blue;}
</style>
</head>

<body>

<h1>This is a header 1</h1>
<hr>

<p>You can see that the style 
sheet formats the text</p>

<p><a href="http://www.w3cschool.cc" 
target="_blank">This is a link</a></p>

</body>
</html>

```
## CSS 语法简介
### CSS 规则
CSS 规则由两个主要的部分构成：选择器，以及一条或多条声明:
![](http://www.runoob.com/images/selector.gif)
1. 选择器: 需要修改样式的HTML元素
2. 属性: 设置的样式属性

### CSS 实例
CSS声明总是以分号`;`结束，声明组以大括号`{}`扩起来。
```
p
{
color:red;
text-align:center;
}
```

### CSS 注释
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
## CSS Id 和 Class

如果你要在HTML元素中设置CSS样式，你要在元素中设置`id` 和 `class` 选择器。

### id 选择器

`id` 选择器可以为标有特定`id`的HTML元素制定特定的样式，只能用于一个元素。    
CSS中`id` 选择器以`#`来定义。以下的样式规则应用于元素属性 id="para1":

```
#para1
{
text-align:center;
color:red;
}
```

### class 选择器
class选择器用于描述一组元素的样式，class选择器可以在多个元素中使用。
CSS中`class` 选择器以`.`来定义。在以下的例子中，所有拥有 center 类的 HTML 元素均为居中。
```
.center {text-align:center;}
```
直接制定特定HTML元素使用class。
```
p.center {text-align:center;}
```
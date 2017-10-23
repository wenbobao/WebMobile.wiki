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

## CSS 选择器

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

### 通用选择器（Universal selector）
通用选择器允许选择一个页面中的所有元素。在大型网页使用它对性能有明显的影响：网页显示比预期要慢，一般情况下不要使用它。
```
* {
  padding: 5px;
  border: 1px solid black;
  background: rgba(255,0,0,0.25)
}
```

### 组合器（Combinators）
在CSS中，组合器允许你将多个选择器组合在一起。有以下四种可用的类型：
* 后代选择器——`空格键`——允许您选择嵌套在另一个元素中的某个元素，不一定是直接的后代;例如，它可以是一个孙子）。
* 子选择器—— `>` ——允许您选择一个元素，该元素是另一个元素的直接子元素。
* 相邻兄弟选择器—— `+` ——允许您选择一个元素，它是另一个元素的直接兄弟元素(也就是说，在它的旁边，在层次结构的同一层)。
* 通用兄弟选择器—— `~` — —允许您选择其他元素的兄弟元素(例如，在层次结构中的相同级别，但不一定就在它的旁边)。

```
<section>
  <h2>Heading 1</h2>
  <p>Paragraph 1</p>
  <p>Paragraph 2</p>
  <div>
    <h2>Heading 2</h2>
    <p>Paragraph 3</p>
    <p>Paragraph 4</p>
  </div>
</section>
```

```
/*选择section元素下所有的p元素，包括子元素和孙子元素*/
section p {
  color: blue;
}
/*选择section元素下的p元素，只包括子元素*/
section > p {
  background-color: yellow;
}
/*选择h2元素直接相连的p元素*/
h2 + p {
  text-transform: uppercase;
}
/*选择与h2元素相同级别的p元素*/
h2 ~ p {
  border: 1px dashed black;
}
```

## 引入样式表

### 外部样式表(External style sheet)

当样式需要应用于很多页面时，外部样式表将是理想的选择。
```
<head>
<link rel="stylesheet" type="text/css" href="mystyle.css">
</head>
```
```
hr {color:sienna;}
p {margin-left:20px;}
body {background-image:url("/images/back40.gif");}
```

### 内部样式表

当单个文档需要特殊的样式时，就应该使用内部样式表。使用 <style> 标签在文档头部定义内部样式表,如下：
```
<head>
<style>
hr {color:sienna;}
p {margin-left:20px;}
body {background-image:url("images/back40.gif");}
</style>
</head>
```
### 内联样式
由于要将表现和内容混杂在一起，内联样式会损失掉样式表的许多优势。请慎用这种方法，例如当样式仅需要在一个元素上应用一次时。    
要使用内联样式，你需要在相关的标签内使用样式（style）属性。Style 属性可以包含任何 CSS 属性。本例展示如何改变段落的颜色和左外边距：
```
<p style="color:sienna;margin-left:20px">这是一个段落。</p>
```

### 多重样式
如果某些属性在不同的样式表中被同样的选择器定义，那么属性值将从更具体的样式表中被继承过来。 

### 多重样式优先级

内联样式）Inline style > （内部样式）Internal style sheet >（外部样式）External style sheet > 浏览器默认样式
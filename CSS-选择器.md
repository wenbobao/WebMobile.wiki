## 简单选择器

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

## 属性选择器
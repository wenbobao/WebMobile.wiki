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

属性选择器是一种特殊类型的选择器，根据元素的属性和属性值来匹配元素。通用语法由方括号[] 组成， 其中包含属性名称，后跟可选条件以匹配属性的值。属性选择器可以根据其匹配属性值的方式分为2类：
* 存在和值属性选择器
* 子串值属性选择器

### 存在和值属性选择器
这些属性选择器尝试匹配精确的属性址：
* [attr]: 该选择器选择包含attr属性的所有元素，不论 attr 的值为何
* [attr=val]: 该选择器仅选择attr属性被赋值为val的所有元素
* [attr~=val]: 该选择器仅选择attr属性的值中有包含 val 值的所有元素

```
我的食谱配料: <i lang="fr-FR">Poulet basquaise</i>
<ul>
  <li data-quantity="1kg" data-vegetable>Tomatoes</li>
  <li data-quantity="3" data-vegetable>Onions</li>
  <li data-quantity="3" data-vegetable>Garlic</li>
  <li data-quantity="700g" data-vegetable="not spicy like chili">Red pepper</li>
  <li data-quantity="2kg" data-meat>Chicken</li>
  <li data-quantity="optional 150g" data-meat>Bacon bits</li>
  <li data-quantity="optional 10ml" data-vegetable="liquid">Olive oil</li>
  <li data-quantity="25cl" data-vegetable="liquid">White wine</li>
</ul>
```
```
/* 
    具有"data-vegetable"属性的所有元素,
    将被给予绿色的文本颜色
*/
[data-vegetable] {
  color: green
}

/* 
    具有"data-vegetable"属性且属性值刚好是"liquid"的所有元素，
    将被给予金色背景颜色 
*/
[data-vegetable="liquid"] {
  background-color: goldenrod;
}

/* 
    具有"data-vegetable"属性且属性值包含"spicy"的所有元素，
    即使某元素的该属性还包含其他属性值，
    都会被给予红色的文本颜色 
*/
[data-vegetable~="spicy"] {
  color: red;
}
```

### 子串值属性选择器

这种情况的属性选择器也被称为“伪正则选择器”，因为它们提供类似 regular expression 的灵活匹配方式，（但请注意，这些选择器并不是真正的正则表达式）：

# 目录
1. [负边距的使用](#fbj) 
2. [掌握z-index](#z-index)
3. [width/height/padding/margin为百分比](#percent)
4. [CSS3中的单位](#measure)


<a name="fbj"></a>
# 负边距的使用
负边距使用虽然比较少但是非常有用，关于负边距我们要知道：
* 负边距不是hack技术，而是完全有效的css
* 负边距符合正常文档流
* 负边距在没有使用浮动的时候元素并不会破坏正常的文档流，所以当你使用负边距把元素向上移动的时候，所有后面的元素也会向上移动
* 具有较好的兼容性，基本被所有现代浏览器支持(IE6的大部分情况也是)
* 当使用了float之后会有不同的表现
* 负边距不是平常使用的属性，所有使用的时候要格外小心

## 在static元素中使用负边距
static元素时默认没有定位的元素，复合正常文档流。

(1)static 元素设定宽度
* 当一个static元素在top/left使用负边距时，它把元素向这个特定的方向拉(不管前面是否有静态元素阻挡)（margin-left：-10px元素会向左移动10px；margin-top:-10px;元素会向上移动10px；块里面的内容也会跟着一起移动；当元素向上移动的时候，后面的元素会跟着一起向上流动） 

* 当一个static元素在bottom/right使用负边距时，它并不会把元素向下或向右拉，元素本身会保持不动，它会将文档流后面的元素往里面拉，从而覆盖自己（即自己会在下一层）。(static  元素忽略 z-index的设置) 

![](http://note.youdao.com/yws/public/resource/0f3d21321700189999c0cb5e616da0ab/2197E6F2F62D4E9594F84BDBC109D2D4)

(2)static 元素不设定宽度

* 给不设定宽度的元素在left/right设置负边距，会把元素像两个方向拉伸；
* 在top/bottom设置负边距同（1）。 
![](http://note.youdao.com/yws/public/resource/0f3d21321700189999c0cb5e616da0ab/3C8E3588BFC24B7A862993E6FB41668D)

## 给浮动元素设置负边距
(1)浮动元素宽度，效果与static元素设置宽高之后使用负边距时一样的
* margin-left：-10px元素会向左移动10px；margin-top:-10px元素会向上移动10px；
* 设置bottom/right负边距元素不会移动，它会将文档流后面的元素往里面拉，从而覆盖自己（即自己会在下一层）

(2)浮动元素不设置宽度，元素由内部元素撑开，与浮动元素设置宽度使用负边距一样。
* margin-left：-10px元素会向左移动10px；margin-top:-10px元素会向上移动10px；
* 设置bottom/right负边距元素不会移动，它会将文档流后面的元素往里面拉，从而覆盖自己（即自己会在下一层）

## 应用
(1) 不添加任何浮动和标签，把单个列表变成3列(这里只是举个例子，实际并不实用)   

![](http://note.youdao.com/yws/public/resource/0f3d21321700189999c0cb5e616da0ab/229A128B120640A593F7E6CC083325C5)  
(2) 通过重叠来达到强调的效果  

故意重叠元素也是一种很好的设计隐喻。重叠效果可以增加深度感从而为突出特定元素。一个很好的例子就像下图，通过重叠来吸引注意力。只要使用z-index属性和一点小创意你就可以做到。   

![](http://note.youdao.com/yws/public/resource/0f3d21321700189999c0cb5e616da0ab/1D3847F9420241469C762CF9C8CE4837)  

(3) 3D效果 
  
  通过使用两个视图的两种颜色创建safari一样有点倾斜的效果。然后通过负边距把其中一个叠加到另一个上面，保持1到2像素的偏移。这样就可以得到机器友好的倾斜字体，就不需要使用图片来达到这样的效果。    
  
  (4) 水平垂直居中元素
  ```
   .parent{
        position: relative;
   }
   .child {
        position:absolute;
        left:50%;
        top:50%;
        width:  100px;
        height:100px;
        margin-left:-50px;/*左外边距设置为负的宽度的一半，就会向左边移动相应的像素*/
        margin-top:-50px;/*上外边距设置为负的高度的一半，就会向上移动相应的像素*/
   }
  ```
<a name="z-index"></a>
# 掌握z-index  
关于z-index很多人都只会基本用法，却不知道其真正生效机制。 
对于一个定位的盒，z-index属性指定了：
* 当前堆叠上下文(stacking context)中该盒的堆叠层级(stack level)
* 该盒是否建立一个堆叠上下文  

CSS 2.1中，每个盒都具有一个用3个维度表示的位置。除了它们的水平和竖直位置，盒还会沿着“Z轴”排列，被格式化成一个叠在另一个上面。当盒在视觉上重叠时，Z轴位置尤为重要。

渲染树绘制到画布上的顺序是根据堆叠上下文来定的，堆叠上下文可以包含堆叠上下文。从其父级堆叠上下文的角度来看，堆叠上下文是不可再分的（atomic），其它堆叠上下文中的盒不可能出现在它的任意盒里

每个盒都属于一个堆叠上下文。给定堆叠上下文中每个定位的（positioned）盒都有一个整型堆叠层级，表示它在同一堆叠上下文中相对于其它堆叠层级的Z轴上的位置。堆叠层级更大的总被格式化在堆叠层级低的前面，盒可以有负的堆叠层级。同一个堆叠上下文中堆叠层级相同的盒按照文档树顺序从后向前堆叠

## 堆叠上下文的创建
* 根元素，也就是<html>元素会创建一个堆叠上下文
* 当一个元素被定位了并且拥有不为auto的z-index值(当z-index未定义或者值为auto时，在IE6,7下会创建新的局部层叠上下文，而在高级浏览器中，按照规范不产生新的局部层叠上下文)
* 当一个元素被设置了opacity，transforms, filters, css-regions, paged media等属性。



## 堆叠顺序(Stack Order)
HTML中的每一元素都是在其他元素的前面或者后面,这就是所谓的堆叠顺序。  

没有涉及z-index和position属性的话，堆叠顺序就是元素在HTML中出现的顺序。  

定位元素(position属性为relative、absolute、fixed) 的堆叠顺序高于  没有被定位的元素。

当父元素的堆叠顺序被设置的时候，这也意味着，它的子元素的堆叠顺序不能高于或低于这一顺序 (相对于父元素的堆叠上下文)。

#### 同一堆叠上下文(也就是层)中的堆叠顺序
- 层的根元素
- 被定位了的子元素并且z-index值为负，相同z-index的情况下，按照HTML元素的书写顺序排列，下面相同。
- 文档流中非定位、非内联子元素（按照出现的顺序排列）
- 非定位浮动子元素
- 内联流，非定位子元素
- 被定位的子元素，并且z-index值为auto 或者 0(堆叠顺序与父元素相同)
- 被定位了的子元素并且z-index值为正数。  


| Position |   Description   |  CSS     |
|:----------:|:---------------:|:-----------:|
|1(bottom)| The element forming the stacking context | **z-index: &lt;integer&gt;** |
| 2 | Child elements with negative stack levels | ** z-index: &lt;negative integer&gt;<br>position: relative &#124; absolute &#124; fixed  **|
| 3 | In-flow, non-inline, non-positioned child elements| ** display: &#47;&#42; not inline &#42;&#47; <br>position: static **|
| 4 | Non-positioned floating child elements| ** float: left &#124; right <br>position: static **|
| 5 |In-flow inline, non-positioned child elements | ** display: &#47;&#42; inline &#42;&#47; <br>position: static **|
| 6 | Child elements with stacking level of 0| ** z-index: auto &#124; 0 <br>position: relative &#124; absolute &#124; fixed **|
| 7(top) | Child elements with positive stack levels| ** z-index: &lt;positive integer&gt; <br>position: relative &#124; absolute &#124; fixed **|  

 

<a name="percent"></a>
# width/height/padding/margin为百分比  

## 没有定位的情况下
* 元素的width/height设置为百分比是相对于父元素的宽高的百分比来计算。

* 元素的padding/margin设置为百分比全部是相对于父元素的**宽度**来计算。
```<style>
    .box {
        width: 800px;
        height: 500px;
        background-color: pink;
        overflow: hidden;
        /*这行代码解决垂直外边距塌陷问题*/
    }
    .one {
        width: 500px;
        height: 200px;
        padding: 50px ;
        margin: 100px;
        background-color: green;
    }
    .two {
        width: 50%;
        /*相对于父元素的宽度 500*50%*/
        height: 50%;
        /*相对于父元素的高度 200*50%*/
        background-color:yellow;
        padding-left: 10%;
        /*相对于父元素的宽度 500*10%*/
        padding-top: 10%;
        /*相对于父元素的宽度 500*10%*/
        margin-left: 10%;
        /*相对于父元素的宽度 500*10%*/
        margin-top: 10%;
        /*相对于父元素的宽度 500*10%*/
    }
</style>
</head>
<body>
<div class="box">
    <div class="one">
        <div class="two"></div>
    </div>
</div>
</body>
```
## 元素设置了定位`position：absolute`
* 元素的width/height设置为百分比时，是相对于祖级元素中第一个非`static`元素的宽高的百分比来计算。
* 元素的padding/margin设置为百分比全部是相对于祖级元素中第一个非`static`元素的**宽度**的百分比来计算。
```
//给box设置positon:relative
//给two设置position:absolute
.two {
        width: 50%;
        /*相对于定位了的父元素的宽度 800*50%*/
        height: 50%;
        /*相对于定位了的父元素的高度 500*50%*/
        background-color:yellow;
        padding-left: 10%;
        /*相对于定位了的父元素的宽度 800*10%*/
        padding-top: 10%;
        /*相对于定位了父元素的宽度 800*10%*/
        margin-left: 10%;
        /*相对于定位了的父元素的宽度 800*10%*/
        margin-top: 10%;
        /*相对于定位了的父元素的宽度 800*10%*/
        position: absolute;

    }
```
### 补充说明
* 元素设置定位`position: relative`与不设置定位效果一样。
* 当父元素的width/height也为百分比时，设置子元素的width/height为百分比，是相对于父元素计算之后的宽高的百分比来计算；设置子元素的padding/margin为百分比是相对于父元素计算之后的**宽度**的比分比来计算。  

<a name="measure"></a>
# CSS3中的单位
| CSS3单位 |绝对or相对单位 |  Description   |  
|:----------:|:---------------:|:---------------:|
| px| 相对单位|  相对于显示器屏幕分辨率|
| em| 相对单位|  相对于元素本身字体大小，但是对于font-size和line-height是相对父元素的字体大小|
| rem| 相对单位|  "root em" 相对于根元素的字体大小|
| vw| 相对单位| 'viewpoint width',1vh等于视窗宽度的1%|
| vh| 相对单位 | 'viewpoint height' , 1vw等于视窗高度的1%|
| vmin| 相对单位 | vw和vh中较小的那个。|
| vmax| 相对单位| vw和vh中较小的那个。|
| ex|相对单位 | 取当前作用效果的字体的'x'的高度，在无法确定x高度的情况下以0.5em计算(IE11及以下均不支持，firefox/chrome/safari/opera/ios safari/android browser4.4+等均需属性加么有前缀)|
| ch| 相对单位| 以节点所使用字体中的“0”字符为基准，找不到时为0.5em(ie10+,chrome31+,safair7.1+,opera26+,ios safari 7.1+,android browser4.4+支持)|
| % | 相对单位|  一般是相对于父元素，但是margin/padding为百分比时相对于父元素的宽度|
| in| 绝对单位|  寸|
| cm|  绝对单位| 厘米 |
| mm| 绝对单位| 毫米|
| pt| 绝对单位| point， 大约1/72寸|
| pc| 绝对单位| pica，大约6pt，1/6寸|





## 参考 

[The Definitive Guide to Using Negative  Margins](https://www.smashingmagazine.com/2009/07/the-definitive-guide-to-using-negative-margins/)    

[What No One Told You About Z-Index ](http://philipwalton.com/articles/what-no-one-told-you-about-z-index/)  

[css3参考手册](http://www.css88.com/book/css/properties/positioning/z-index.htm)    

[How z-index Works](https://bitsofco.de/how-z-index-works/)


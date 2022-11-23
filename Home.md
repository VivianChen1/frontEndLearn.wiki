##   html

### 1. 书写规范

```
<!DOCTYPE html>   约束，声明              
<html lang="en">  htlm标签，表示html的开始  "en"表示英文，"zh_CN"表示中文； html标签一般分为两部分，head和body
<head>   表示头部信息，一般包含三部分，title标签、css样式、js代码。内容不会在网页中出现。
    <meta charset="UTF-8">  表示当前页面使用UTF-8字符集(最通用的)。中国用的是GBK
    <title>标题</title>  表示标题
</head>  
<body>  body标签是整个html页面显示的主体内容(所有空白界面浏览器打开的界面都是body主体)
    主体内容
</body>
</html>
```

>meta主要用于设置网页中的一些元数据，元数据不是给用户看的
>
>​		charset  指定网页的字符集
>
>​		name     指定的数据的名称
>
>​		content  指定的数据内容
>
>​		keywords表示网站的关键字，可以同时指定多个。在浏览器搜索关键字时，会出现在网页
>
>		 <meta name="keywords"  contend="网上购物，网上商城"></meta>
>
>当在浏览器搜索购物时，网页标签写了这句话的，比如淘宝，京东，就会被推荐出来

注释：<!--     -->

### 2. 标签

####      1. 标签介绍(标签就是元素)

1. 标签的格式: <标签名>封装的数据 </标签名>

2. 标签名大小写不敏感。 

3. 标签拥有自己的属性。 

   ​    属性是一个名值对(x=y)，属性用来设置标签中的内容如何显示

   ​      i. 基本属性：[^bgcolor ]="red"  可以修改简单的样式效果 

   ​     ii. 事件属性： onclick="alert('你好！');"  可以直接设置事件响应后的代码。

4. 标签又分为，单标签和双标签。 

   ​     i. 单标签格式： <标签名 >   `br 换行`  `hr 水平线`  `input `

   ​    ii. 双标签格式: <标签名> ...封装的数据...</标签名>

#### 2. 标签语法

1. 标签不能交叉嵌套
2. 标签必须正确关闭
3. 属性必须有值，属性值必须加引号
4. 注释不能嵌套

#### 3. 常用标签

##### 1. font字体标签

  `<font color="red" face="宋体" size="3"> 想要写的内容</font>`

##### 2. 特殊字符

一些字符在html中，会被用到格式上，例如`<br>`它只会换行，不会显示`<br>`

![image-20201116213307461](C:\Users\chen'na'a'a\AppData\Roaming\Typora\typora-user-images\image-20201116213307461.png)

*在html中，连续空格只会保留一个。所以像想要多个空格，要用字符实体*

#####  3. 标题标签

`h1  h2  h3  h4  h5  h6 `

>从h1到h6重要性递减
>
>h1在网页中的重要性仅次于title，一般情况下一个页面只会有一个
>
>一般情况下，标题标签只会使用h1-h3，h4到h6很少用

> align是对齐属性
>
> left           左对齐(默认) 
>
> center     居中
>
> right        右对齐

`<h1 align="left">标题1</h1>`

```
<hgroup>  hgroup标签用来为标题分组，可以将一组相关的标签同时放入到hgroup
	<h1>回乡偶书二首<h1>
	<h2>其一<h2>
</hgroup>
```

##### <font color="red">4. 超链接</font>

>  a 标签是超链接
>  	href 属性设置连接的地址
>  			href="#"，点击超链接会跳转到当前页面的顶部位置
>  			href="#目标元素的id属性"，会跳转到页面的指定位置
>  ​	target 属性设置哪个目标进行跳转
>  		  _self    表示当前页面(默认值)
>  		 _blank   表示打开新页面进行跳转
>
>  ​	text-decoration: none  去掉下划线

`<a href= "http://localhost:8080" target="_self">百度</a>`

```
<a href="#bottom">去最后一段</a>
...
<p id="bottom">这是最后一段</p>
此时点击去最后一段这个超链接，就会跳转到id是bottom的位置
```

**id属性**
​	--每一个标签都可以添加一个id属性
​	--id属性就是元素的唯一标识，同一个页面中不能出现重复的id属性

##### 5. 列表标签

* 无序列表

```
ul 是无序列表
   type 属性可以修改列表前面的符号
li 是列表项
```

* 有序列表

````
ol 是有序列表
li是列表项
````

* 定义列表

 ```
dl是定义列表
dt表示定义的内容
dd对内容进行解释说明
 ```

列表之间可以互相嵌套

##### 6. 图片标签

> img 是图片标签，用来显示图片  (img是一个自结束标签)
>
> ​	 src 属性设置图片路径
>
> ​	width 属性设置图片宽度
>
> ​	height 属性设置图片高度(宽度和高度只修改一个，则另一个会等比例缩放)
>
> ​	border 属性设置图片边框大小
>
> ​	alt  图片的描述，这个描述默认情况下不会显示，有些浏览器会在图片无法加载时显示
>
> ​		   搜索引擎会根据alt中的内容来识别图片

>图片格式
>
>​	jpeg(jpg)  支持的颜色比较丰富，不支持透明效果，不支持动图
>
>​					  一般用来显示照片
>
>​	gif              支持的颜色比较少，支持简单透明，支持动图
>
>​					   颜色单一的图片，动图
>
>​	png   	     支持颜色丰富，支持复杂透明，不支持动图
>
>​						颜色丰富，复杂透明图片
>
>​	webp		  专门用来表示网页中的图片
>
>​						具备其他图片所有优点，而且文件还小
>
>​						缺点：兼容性不好
>
>​	base64       将图片使用base64编码，这样可以将图片转化为字符，通过字符的形式来引入图片
>
>​						一般都是需要和网页一起加载的图片才使用base64
>
>效果一样，用小的
>
>效果不一样，用效果好的

##### 7. 表格标签

> table 标签是表格标签
>
> ​	cellspacing 设置单元格间距

> tr 是行标签   （表格有若干行）
>
> th 是表头标签   (可以横着，可以竖着)
>
> td 是单元格标签 
>
> ​	默认情况下元素在td中是垂直居中的，可以通过vertical-align 来修改

>border-spacing:指定边框之间的距离
>
>border-collapse：collapse 设置边框合并

>表格可以分为三个部分：
>
>thead 头部
>
>tbody 主体
>
>tfoot 尾部
>
>​    --如果表格中没有使用tbody而是直接使用tr,那么浏览器会自动创建一个tbody,并且将tr全部放到tbody中，所以tr不是table的子元素

> <font color="red">跨行跨列表格</font>
>
> ​	colspan 属性设置跨列
>
> ​	rowspan属性设置跨行

##### 8.iframe框架标签(内嵌窗口)

*可以在一个html页面上，打开一个小窗口，去加载一个单独的页面*

> 如果要加载多个可供选择的页面，iframe和a标签组合使用
>
> 使用步骤：
>
> 1.在iframe标签中使用name属性定义一个名称
>
> 2.在a标签target属性上设置iframe的name属性值
>
> ```
> <iframe name="abc"></iframe><br/>
> <a href="hello.html" target="abc">hello页面</a>
> 
> <a src="www.baidu.com">引入网址
> ```

##### <font color="red">9.表单标签</font>

*表单是html页面中，用来收集用户信息的所有元素集合，然后把这些信息发送给服务器*

```
form 标签就是表单
	input type="text"       文件输入框  value设置默认显示内容
	input type="password"   密码输入框  value设置默认显示内容
	input type="radio"      单选框(单选时要用name对其进行分组，只有同一组的两个元素，才能保证只能同时选一个)  checkde="checked"表示默认选中
	input type="checkbox"   复选框      checkde表示默认选中
	input type="file"       文件上传域
	input type="submit"     隐藏域 (要发送某些信息，不需要用户参与。提交的时候会 同时发送给服务器)
	
	buttom type="reset"     重置按钮    value修改按钮上的文本
	buttom type="submit"    提交按钮    value修改按钮上的文本
	buttom type="buttom"    创建按钮
	
	select                  下拉列表框  option标签是下拉列表框选项 
	                         select="selected"设置默认选中
	
	textaera                表示多行文本输入框(起始和结束标签中的内容是默认值)
                            rows 设置可以显示几行
                            cols 设置每行显示几个字符

```

1. 表单提交没有发送给服务器的情况：

   + 表单项没有name属性值(<font color="red">所以所有项都要加name</font>)
   + 单选、复选、下拉列表等这种选择框需要添加value属性

2. autocomplete="on/off" 开启/关闭自动补全

   readonly 将表单项设置为只读，数据会提交

   disabled 将表单设置为禁用，数据不会提交

   autofocus 设置表单项自动获取焦点

3. form标签属性

+ action属性设置提交的服务器地址

+ method属性设置提交的方式为get(默认)或post

  + get请求

    + 浏览器地址栏中的地址是：属性[+?+请求参数]

      ​	请求参数的格式为：name=value值&name=value

    + 不安全

    + 有数据长度的限制

  + post请求

    + 浏览器地址栏中只有action属性值

     + 相对于get请求要安全

     + 理论上没有数据长度的限制

完整

>```
><form action="http://baidu.com" method="post">
><input type="hidden" name="action" value="login"/>
><h1 align="center">用户注册</h1>
><table>
>   <tr>
>       <td>用户名称：</td>
>       <td>
>           <input type="text" name="username" />
>       </td>
>   </tr>
>   <tr>
>       <td>用户密码：</td>
>       <td><input type="password" name="password"/></td>
>   </tr>
>   <tr>
>       <td>确认密码：</td>
>       <td><input type="password" name="qpassword"/></td>
>   </tr>
>   <tr>
>       <td>性别：</td>
>       <td>
>           <input type="radio" name="sex" value="boy"/>男<input type="radio" name="sex" value="girl"/>女
>       </td>
>   </tr>
>   <tr>
>       <td>兴趣爱好：</td>
>       <td>
>           <input type="checkbox" name="hobby" value="java"/>java
>           <input type="checkbox" name="hobby" value="cpp"/>c++
>           <input type="checkbox" name="hobby" value="php"/>PHP
>       </td>
>   </tr>
>   <tr>
>       <td>国籍：</td>
>       <td>
>           <select name="country">
>               <option value="none">--请选择国籍--</option>
>               <option value="cn">中国</option>
>               <option value="usa">美国</option>
>               <option value="jp">日本</option>
>           </select>
>       </td>
>   </tr>
>   <tr>
>       <td>自我评价：</td>
>       <td><textarea name="desc" rows="10" value="20">默认值在这</textarea></td>
>   </tr>
>   <tr>
>       <td>
>           <input type="reset" value="重置"/>
>       </td>
>       <td>
>           <input type="submit" value="提交"/>
>       </td>
>   </tr>
></table>
></form>
>
>```

##### 10.布局标签(结构化语义标签)

 header 表示网页的头部

main      表示网页的主体部分(一个页面中只会有一个main)

footer    表示网页的底部

nav        表示网页中的导航

aside     表示和主体相关的其他内容(侧边栏) 

article    表示一个独立的文章

**div 没有语义，就用来表示一个区块，目前div是主要布局元素**

**span  行内元素，没用语义，一般用于在网页中选中文字**



##### 11.其他标签

(1)div  默认独占一行

(2)span 它的长度是封装数据的长度

(3)p段落标签  默认会在段落上方或下方各空出一行来(如果已有就不再空)

[^bgcolor ]: 背景颜色

(4)音视频播放

​	audio标签用来向页面中引入一个外部的音频文件

​	音视频文件引入时，默认情况下不允许用户自己控制播放和停止

​		属性：

​				controls是否允许用户控制播放

​				autoplay音频文件是否自动播放

​				loop音乐是否循环播放

​				

##### 12.块元素,行内元素,行内块元素

(1)块元素：
​		在页面中独占一行
​		元素的宽，高，行高，顶部，底部边距都可以设置
​		元素的宽高不设置时，和父元素的宽高一致
​		在网页中一般通过块元素来对页面进行布局
eg：div   p  h1-h6	ul/ol	form	table	blockquote(表示一个长引用)

(2)行内元素：
​		在页面内不会独占一行
​		元素的宽，高，行高，顶部，底部的边距都不能设置
​		元素的宽度就是它包含的文字或图片的宽度
​		行内元素主要用来包裹文字
eg：span	a	i	b	em(em标签用于表示语音语调的一个加重)    strong(表示强调重要内容)   q(表示一个短引用)     

(3)行内块元素
​		不会独占一行
​		元素的宽，高，行高，顶部，底部边距都可以设置
eg：img	input	td

(4)一般情况下会在块元素中放行内元素，而不会在行内元素中放块元素
​	块元素中基本上什么都能放
​	p元素中不能放任何的块元素

### 注意事项

1、文本框标签textarea里添加文本后，再次显示是换行会被改为一个空格，想要仍然显示换行，在要显示地方的标签加样式

``` white-space: pre-wrap```


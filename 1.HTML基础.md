1.例子：

    <h1>Hello</h1>

   一个 HTML 元素。大部分 HTML 元素都有一个开始标记和一个结束标记。开始标记像这样：

    <h1> 

    结束标记像这样：

    </h1>

2.引入h2元素。这些元素用来告诉浏览器，网站的结构是什么样子。h1元素通常被用作主标题，h2元素通常被用作副标题，还有h3、h4、h5、h6元素，它们分别用作不同级别的标题。

在h1元素下面创建一个h2元素，元素内容为：CatPhotoApp

    <h1>Hello World</h1>
    <h2>CatPhotoApp</h2>

3.p是paragraph的缩写，通常被用来创建一个段落，就和你写作文一样。

你可以像这样创建一个段落：

    <p>I'm a p tag!</p>


在h2元素下面新增一个p元素，元素内容是：Hello Paragraph

    <h1>Hello World</h1>
    <h2>CatPhotoApp</h2>
    <p>Hello Paragraph</p>

4.HTML的注释:

    <!--   -->

5.HTML5 元素介绍:HTML5引入了很多更具描述性的 HTML 元素，例如：header、footer、nav、video、article、section等等。这些元素让 HTML 更易读，同时有助于搜索引擎优化和无障碍访问。main元素让搜索引擎和开发者瞬间就能找到网页的主要内容。

在现有的段落下创建一个新的段落，段落内容为：养猫有的时候，就是介于爱与恨之间，当你钦羡别人萌宠这么可爱的时候，你一定没有想过，猫咪会到处掉毛，甚至会屯老鼠，啃鞋子，用爪子爬门，你不理它，它就挠你，你要对它发脾气，它会比你更来劲。所以，猫咪慎入，没有一定的准备，切勿随便去侍养动物。它们一旦认定你了，你就是它们的主人，如果你抛弃它们，它们必定心中重创。

在第一个段落前添加

    <main>

在第二个段落后添加

    </main>

结果：

    <h2>猫咪</h2>
    <main>
    <p>在大家心目中，猫是慵懒和可爱的化身，它可以睡饱了再起来吃饭，可以逗趣小耗子，可以卖得了萌，使得了坏，这样百变的小怪兽就集结在一只宠物上，怎能不惹人怜爱。</p>
    <p>养猫有的时候，就是介于爱与恨之间，当你钦羡别人萌宠这么可爱的时候，你一定没有想过，猫咪会到处掉毛，甚至会屯老鼠，啃鞋子，用爪子爬门，你不理它，它就挠你，你要对它发脾气，它会比你更来劲。所以，猫咪慎入，没有一定的准备，切勿随便去侍养动物。它们一旦认定你了，你就是它们的主人，如果你抛弃它们，它们必定心中重创。</p>
    </main>

6.用img元素来为你的网站添加图片，其中src属性指向一个图片的地址。例如：

    <img src="https://www.your-image-source.com/your-image.jpg">

注意：img元素是没有结束标记的。所有的img元素必须有alt属性，alt属性的文本是当图片无法加载时显示的替代文本，这对于通过屏幕阅读器来浏览网页的用户非常重要。注意：如果图片是纯装饰性的，用一个空的alt是最佳实践。理想情况下，alt属性不应该包含特殊字符，除非需要。

让我们给上面例子的img添加alt属性。

    <img src="https://www.your-image-source.com/your-image.jpg" alt="作者站在沙滩上竖起两个大拇指">

7.可以用a锚点（Anchor，简写a）来实现网页间的跳转。锚点需要一个href属性指向目的地，它还需要有锚点文本，例如：

    <a href="https://freecodecamp.one">传送至 freecodecamp.one</a>

然后你的浏览器会显示一个可以点击的文本"传送至freecodecamp.one"，点击该文本就会跳转到https://freecodecamp.one。

8.用锚点实现网页内部跳转:锚点同样也可以用来在网页内不同区域的跳转。

设置锚点的href属性值为井号#加上想跳转区域对应的id属性值，这样就可以创建一个内部跳转。id是用来描述网页元素的一个属性，它的值在整个页面中唯一。下面是用来创建内部锚点的例子：

    <a href="#contacts-header">Contacts</a>
    ...
    <h2 id="contacts-header">Contacts</h2>

当用户点击了Contacts链接，页面就会跳转到网页的Contacts区域。

另一个例子：通过修改href属性为#footer来更改外部链接为内部链接，同时修改文本cat photos为Jump to Bottom。

移除target="_blank"属性避免点击链接会打开新的元素页。注意target="_blank"的意思是打开新标签页。

然后添加一个<footer>元素，它的id值为footer。

未修改时：
    
    <h2>CatPhotoApp</h2>

    <main>
  
    <a href="http://freecatphotoapp.com" target="_blank">猫图</a>
  
    <img src="http://cdn.freecodecamp.cn/relaxing-cat.jpg" alt="一只仰卧着的萌猫">
  
    </main>
  
    <footer>Copyright Cat Photo App</footer>

修改后：

    <h2>CatPhotoApp</h2>
    <main>
  
    <a href="#footer">Jump to Bottom</a>
  
    <img src="http://cdn.freecodecamp.cn/relaxing-cat.jpg" alt="一只仰卧着的萌猫">
  
    </main>
  
    <footer id="footer">Copyright Cat Photo App</footer>

9.将锚点嵌套在段落中：你可以在其他文本元素内嵌套链接。

    <p>
    Here's a <a target="_blank" href="http://freecodecamp.one"> link to freecodecamp.one</a> for you to follow.
    </p>

让我们来分解这个例子：

通常，文本是被包裹在p段落内：

    <p> Here's a ... for you to follow. </p>

接下来是anchor锚点

    <a>

需要结束标记：

    </a>

即：

    <a> ... </a>

target是锚点的一个属性，它指定了会以什么方式来打开链接，属性值 "_blank"的意思是链接会在新标签(元素)页打开。

href是锚点的另一个属性：它指定了链接的 URL 地址：

    <a href="http://freecodecamp.one"> ... </a>

锚点元素内的文本："link to freecodecamp.one"，会显示为一个可以点击的链接：

    <a href=" ... ">link to freecodecamp.one</a>

10.用 # 号来创建固定链接:有时你想为网站添加一个锚点，但如果你还不确定要将它链接到哪儿，这时可以使用固定链接。

在后面的课程中我们会学到：如何轻松通过JavaScript更改链接指向的地址。

href属性的当前值是指向 "http://freecatphotoapp.com"，将href属性的值替换为#，也称为井号，就可以创建固定链接。

例如: href="#"

11.你可以通过把元素嵌套进锚点里使其变成一个链接。

把你的图片嵌套进锚点。举例如下：

    <a href="#"><img src="http://cdn.freecodecamp.cn/running-cats.jpg" alt="三只萌萌的小猫"></a>

把锚点的href属性设置为#，就可以创建固定链接。

把现存的图片嵌套进锚点中。

当鼠标悬停在图片上时，鼠标的光标如果从箭头指针变成手形指针，那么此时图片就是一个链接了。

href中内容是点击图片后将跳转到的链接。
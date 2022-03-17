## 渲染树
> domTree -> DOM树 构建遵循深度优先解析原则
> cssTree -> CSS树（样式结构体）
> domTree + cssTree -> renderTree（渲染树）构建完毕后 -> 浏览器会根据它绘制页面。
* 渲染树每个节点都有自己的样式
* 渲染树不包含dispaly: none、head之类不需要绘制的元素
* 渲染树包含visibility: hidden元素
* 所有的元素在渲染树上都有宽高，因此渲染树上的每一个节点都会被当作一个box，具有内容填充 边距 边框 位置 大小 其他样式等
## 回流
* 当JS对页面的节点操作时，会产生回流（reflow）或重绘（repaint）
* 节点的尺寸、布局、位置、display: none、block等操作会引起渲染树一部分或者全部重新构建  ->  形成回流
* 回流时，浏览器会重新构建受影响部分的渲染树  ->  回流完成，浏览器会根据新的渲染树重新绘制受影响的节点，这个过程就叫重绘。
## 引起回流的因素
1. DOM节点增加、删除
2. DOM节点位置变化
3. 元素尺寸、边距、填充、边框、宽高等发生变化
4. DOM节点display显示与否
5. 页面渲染初始化
6. 浏览器窗口尺寸变化  ->  resize
7. 向浏览器请求某些样式信息。比如：offsetWidth、scrollTop、clientHeight、width、height、getComputedStyle、currentStyle等
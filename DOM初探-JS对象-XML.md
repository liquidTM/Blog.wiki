# DOM初探
## 1. DOM的概念
DOM(Document Object Model)：文档对象模型，是用来呈现以及与任意 HTML 或 XML文档交互的API。DOM 是载入到浏览器中的文档模型，以节点树的形式来表现文档，每个节点代表文档的构成部分（例如:页面元素、字符串或注释等等）。
## 2. DOM模型
模型： 是一个封装好了的有结构的一套方法，能够去处理相应的事情
dom无非就是操作html和xml，dom模型建立了一套完整的方法集合，这一套方法集合就是模型
## 3. DOM的作用
* 操作XML
```
//todo
```
* 操作HTML内联样式
```
//todo
```
dom无法操作样式表，但是可以操作内联样式，因为内联样式的优先级的高于样式表的
# JavaScript 标准内置对象
1. 值属性
> Infinity，NaN，undefined，globalThis
2. 函数属性
> eval()，uneval()，isFinite()，isNaN()，parseFloat()，parseInt()，decodeURI()，decodeURIComponent()，encodeURI()，encodeURIComponent()
3. 基本对象：包括一般对象、函数对象和错误对象
> 基本对象：Object，Function，Boolean，Symbol

> 错误对象：Error，AggregateError，EvalError，InternalError，RangeError，ReferenceError，SyntaxError，TypeError，URIError

> 数字和日期对象：Number，BigInt，Math，Date

> 字符串：String，RegExp。用来表示和操作字符串的对象。

> 可索引的集合对象：Array，Int8Array，Uint8Array等。

> 使用键的集合对象：Map，Set，WeakMap，WeakSet，支持按照插入顺序来迭代元素

> 结构化数据：ArrayBuffer，SharedArrayBuffer，Atomics，DataView，JSON，这些对象用来表示和操作结构化的缓冲区数据，或使用 JSON （JavaScript Object Notation）编码的数据。

> 控制抽象对象：Promise，Generator，GeneratorFunction，AsyncFunction

> 反射：Reflect，Proxy

> WebAssembly

> arguments
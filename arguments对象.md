### 1. Arguments对象
- 非箭头函数内部对应参数值的实参列表，是内置局部变量，类数组对象（Array-like）。
```
function test(a, b, c) {
  console.log(arguments);
  console.log(arguments.toString());  //[object Arguments]
  console.log(Array.isArray(arguments));  //false
  console.log(arguments.callee);  //arguments对象的callee属性 -> 宿主对象test
}
```
### 2. 类数组对象：
- 有length属性
- 从0开始的属性下标
- 没有数组的内置方法（build-in methods）-------- 内部方法（internal method）：我们没法调用的内部底层方法

### 3. arguments和参数的共享关系
- 形参、实参默认情况下会有共享关系
```
function test(a) {
  a = 10;
  console.log(a, arguments[0]);  //都是10
}
test(1);

function test1(a) {
  arguments[0] = 100;
  console.log(a, arguments[0]);  //都是100
}
test(1);
```
- 形参中但凡有一个参数有默认值，arguments都不会跟踪对应参数最终的值
```
function test(a = 100, b) {
  a = 10;
  b = 20;
  console.log(a, arguments[0]); // 10  1  
  console.log(b, arguments[1]); // 20  2 
}
test(1, 2);

function test1(a = 100, b) {
  arguments[0] = 1000;
  arguments[1] = 2000;
  console.log(a, arguments[0]); // 1  1000
  console.log(b, arguments[1]); // 2  2000 
}
test1(1, 2);
```
- 严格模式下，arguments也不会跟踪对应参数最终的值。
```
function test(a, b) {
  'use strict';
  a = 10;
  b = 20;
  console.log(a, arguments[0]); //10  1
  console.log(b, arguments[1]); //20  2
  console.log(arguments.callee); //报错
}
test(1, 2);
```
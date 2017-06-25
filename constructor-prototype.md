# 对象(Object)
js中，一切变量皆为对象！
# 构造函数(constructor)

在js中任何类型对象都有construtor属性，这是js语言设计者设定的;
### js的原生对象
````javascript
	// Boolean/布尔(对象)
	Boolean.constructor //  function Boolean() { [native code] }
	// Number/数字(对象)
	Number.constructor //  function Number() { [native code] }
	// String/字符(对象)
	String.constructor //  function String() { [native code] }
	// Array/数组(对象)
	Array.constructor //  function Array() { [native code] }
	// Function/函数(对象)
	Function.constructor //  function Function() { [native code] }
	// Object/对象
	Object.constructor //  function Function() { [native code] }
````
### 自定义对象/实例
````javascript
	// 布尔(对象)
	var bool = true;
		bool.constructor //  function Boolean() { [native code] }
	// 数字(对象)
	var num = 0; 
		num.constructor //  function Number() { [native code] }
	// 字符(对象)
	var str = "str";
		str.constructor //  function String() { [native code] }
	// 数组(对象)
	var arr = [];
		arr.constructor //  function Array() { [native code] }
	// 函数(对象)
	var fn = function(){};
		fn.constructor //  function Function() { [native code] }
	// 对象
	var obj = {};
		obj.constructor //  function Function() { [native code] }
````
同一类型的constructor 是一样的，
# 对象原型(prototype)

“Javascript 只有一种结构：对象。每个对象都有一个私有属性(称为是[[Prototype]])。”( [摘自MDN](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Inheritance_and_the_prototype_chain) );


### js的原生对象
对象都有对应的原型对象(Prototype Object)，通过prototype方式来指向 "原型对象";
````javascript
        // Boolean/布尔(对象)
	Boolean.prototype 
	//  Boolean {[[PrimitiveValue]]: false, constructor: function, toString: function, valueOf: function}

	// Number/数字(对象)
	Number.prototype 
	//  Number {constructor: function, toExponential: function, toFixed: function, toPrecision: function, toString: function…}

	// String/字符(对象)
	String.prototype 
	//  String {length: 0, constructor: function, charAt: function, charCodeAt: function, endsWith: function…}

	// Array/数组(对象)
	Array.prototype 
	// [constructor: function, toString: function, toLocaleString: function, join: function, pop: function…]
	
	// Function/函数(对象)
	Function.prototype 
	//  function () { [native code] }

	//Object/对象
	Object.prototype 
	//  Object {__defineGetter__: function, __defineSetter__: function, hasOwnProperty: function, __lookupGetter__: function, __lookupSetter__: function…}
````
## 实例
实例(object of a function)，没有prototype属性；

````javascript
	var a = 1;
		a.prototype;    // undefined;
	var arr = new Array();
		arr.prototype;  // undefined;
        var obj = {};
                obj.prototype;  // undefined;
	//其中Function是个例外：
	var fn = function(){};
		fn.prototype   // function Object {constructor: function};
	var fn1 = new Function();
		fn1.prototype 	// function Object {constructor: function};

````
# 继承
`JavaScript 对象有一个指向一个原型对象的链。当试图访问一个对象的属性时，它不仅仅在该对象上搜寻，还会搜寻该对象的原型，以及该对象的原型的原型，依此层层向上搜索，直到找到一个名字匹配的属性或到达原型链的末尾。`( [摘自MDN](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Inheritance_and_the_prototype_chain) )
### 原型链
`"Javascript 只有一种结构：对象。每个对象都有一个私有属性(称为是[[Prototype]]), 它持有一个连接到另一个称为其 prototype 对象的链接。"`( [摘自MDN](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Inheritance_and_the_prototype_chain) );

上面提到对象都有constructor属性(typeof obj.constuctor == “function”); function都有prototype属性;于是便有了这样无限的递归;
![prototype-chain.png](./image/prototype-chain.png)
````javascript
	var obj = {};
	typeof obj.constructor                                         // "function"
	!!obj.constructor                                              // true;
	!!obj.constructor.prototype                                    // true;
	!!obj.constructor.prototype.constructor                        // true;
        !!obj.constructor.prototype.constructor.prototype.             // true；
        !!obj.constructor.prototype.constructor.prototype.constructor  // true;
	//当试图访问一个对象的属性时，搜寻该对象的原型，以及该对象的原型的原型......
````
# 对象原型拓展
### 那么如何给对象添加属性？？？
Object = {
  prototype : {"忽略内部属性"},
  constructor : {"忽略内部属性"}
}
Object.prototype = {
  constructor : {}
}
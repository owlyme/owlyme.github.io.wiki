# What is *this* ?
  在JS中 **this** 是让人头疼的的问题，经常会在函数调用时迷失。
## 函数中的**this**
  `this`是在函数被调用是确定的，在函数被调用/执行前，`this`是不确定，谁也弄不清楚；当函数被调用时，`this`指向调用这个函数的对象。
````javascript
//在全局环境中创建一 fn 函数；此时fn 属于全局对象 window 的一个方法，
//fn调用执行时，便是 window 调用了它；
function fn(){
  console.log( this );
}
fn();            // Window ;
window.fn()      // Window ;

//创建一 object,且给它配置一个方法；
//objFn()调用执行时，调用它的对象是 obj ；
var obj = {
  objFn :　function(){
    console.log( this );  
  }
};
obj.objFn();    // Object ;

//构造函数
var Xy = function (){
  this.fn = function(){
            console.log( this );  
           };
};
var xy = new Xy();
xy.fn();       // Xy ;



````